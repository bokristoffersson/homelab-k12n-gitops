# Homelab K12n GitOps Project

## Project Overview

This is a Kubernetes homelab managed with GitOps using FluxCD. The infrastructure runs on a CIS-hardened k3s cluster: a Lenovo M720q (amd64) control-plane with two Raspberry Pi agents (arm64), running services for home automation, monitoring, and data collection. (Migrated from the original two-Pi cluster in 2026-07; see `docs/MIGRATION_M720Q.md`.)

## Infrastructure

- **Cluster Type**: k3s (embedded etcd, CIS-hardened: secrets-encryption, protect-kernel-defaults, audit log, PSA baseline)
- **Nodes** (static IPs; the box has no mDNS, so always use IPs):
  - `m720q` — 192.168.50.212, amd64, control-plane + etcd; **primary Longhorn storage node** (1 TB NVMe at `/var/lib/longhorn`)
  - `pi0` — 192.168.50.210, arm64, agent (Pi4; compute-only — excluded from Longhorn as it runs off an SD card (Longhorn node CR `allowScheduling: false`, set by hand after a rejoin). Homebridge is pinned here for HomeKit.)
  - `pi1` — 192.168.50.211, arm64, agent (Pi5; NVMe — second Longhorn storage node + runs Prometheus).
  Both Pis run **Ubuntu 24.04 LTS** (kernel 6.8 raspi), m720q runs 26.04: the 26.04 raspi stack oopses on the Pi 5 (see Recent Changes).

  **Longhorn storage nodes: `m720q` + `pi1`** (default replica count 2; `pi0` excluded). A `longhorn` PVC attaches to a pod on any node — the engine runs with the pod and reaches replicas over the network — so a Longhorn PVC is compatible with a `nodeSelector` pin to `m720q` (it keeps a local replica there plus a redundant copy on `pi1`).
- **Architecture**: multi-arch (amd64 + arm64) — workload images MUST build for both so they can schedule on any node
- **Container Registry**: GitHub Container Registry (ghcr.io)

### Key Technologies
- **GitOps**: FluxCD for continuous deployment
- **Kubernetes**: k3s cluster (CIS-hardened; multi-arch amd64+arm64)
- **Authentication**: Authelia (OIDC IdP, config-as-code at `https://auth.k12n.com`) + oauth2-proxy (auth gateway)
- **Ingress**: Traefik with ForwardAuth middleware
- **Databases**:
  - TimescaleDB (telemetry data)
  - Authelia stores identity in a file-based user backend (sealed secret) with local storage — no identity PostgreSQL
- **Message Broker**: Redpanda (Kafka-compatible)
  - Topics managed via `rpk` commands in Kubernetes Job (not operator/CRDs)
  - Single-node cluster in `redpanda-v2` namespace
- **MQTT**: Mosquitto broker
- **Data Pipeline**: mqtt-kafka-bridge (Redpanda Connect/Benthos)

### Applications
- **homelab-api**: Rust/Axum read-only REST API serving TimescaleDB data (energy, heatpump, temperature)
- **heatpump-web**: React/TypeScript frontend SPA
- **homelab-settings-api**: Rust/Axum API managing homelab settings including heatpump (Kafka consumer: `homelab-settings-api` group)
- **energy-ws**: Rust/Axum WebSocket server streaming real-time energy data from Redpanda
- **TimescaleDB sink**: Redpanda Connect deployment in ns `timescaledb` (`redpanda-connect`) that writes telemetry topics into TimescaleDB. Config in `gitops/apps/timescaledb/configs/`; there is no custom sink service
- **mqtt-kafka-bridge**: MQTT to Kafka/Redpanda bridge (Redpanda Connect)
- **gasa-api / gasa-web**: driving-practice booking app at `https://gasa.k12n.com` (Rust/Axum + React) with dedicated PostgreSQL in ns `gasa`. Auth differs from the other apps: the whole subdomain sits behind oauth2-proxy ForwardAuth and the API trusts only `X-Auth-Request-*` headers (no JWT validation); admin = email allowlist in `gitops/apps/gasa/configs/gasa-api-config.yaml`. Migrations live in `gitops/apps/gasa/migrations/`.
- **minecraft**: itzg/minecraft-server in ns `minecraft`, pinned to `m720q` (Longhorn PVC), LAN-exposed via ServiceLB
- **granbok**: bookkeeping for Bo's company (private repo `bokristoffersson/granbok`; requirements in its `deploy/HOMELAB.md`). ns `granbok`: core + Slack agent (exactly 1 replica each, Recreate), own PostgreSQL 18 and RustFS object store on `longhorn-retain` PVCs pinned to `m720q`. Web login is OIDC via Authelia (client `granbok`, only `group:granbok`, `two_factor`); the iOS app logs in as public client `granbok-app` (PKCE, audience `https://granbok.k12n.com` = `GRANBOK_APP_AUDIENCE`, claims policy puts `preferred_username` in the access token) and calls `/app/v1`. `GRANBOK_OWNER_USERNAME` stays unchanged in the core's secret (Flyway still reads it); the agent has no configured owner and works for whoever linked their chat in the web UI. The core (not the agent) reads the receipt mailbox over IMAP (`GRANBOK_RECEIPT_MAILBOX`, plus address per account; allowed senders are set per account in the web UI). The core sends APNs push to the app with the key in sealed secret `granbok-push`, mounted at `/push`. **LAN-only**: `https://granbok.k12n.com` resolves via Pi-hole to an nginx gateway (ServiceLB 443, ufw LAN-only) that blocks `/api/`; no tunnel hostname, no Traefik route. Legal 7-year retention: **never delete the namespace or its PVCs, never edit the DB/object store directly** (namespace + PVCs carry Flux `prune: disabled`).

### IoT Devices
- Tasmota smart plugs (single-channel)
  - Commands on `cmnd/{plug_id}/POWER`; state echoes on `stat/{plug_id}/POWER` (transitions only) and `tele/{plug_id}/STATE` (periodic, TelePeriod)
  - The mqtt-kafka-bridge streams only match single-channel topics — a multi-channel device (`POWER1`/`POWER2`) needs new bridge topic filters
- Shelly H&T Gen3 (temperature/humidity sensor)
  - MQTT topic: `shellyhtg3-e4b32322a0f4/events/rpc`
  - Wakes every 1 minute, sends on temp change ≥0.5°C or humidity ≥5%
  - Forced update every 2 hours

## Architecture Highlights

### Authentication Flow
1. Frontend (heatpump-web) uses OIDC authorization code flow with Authelia (`https://auth.k12n.com`)
2. The SPA authenticates via an oauth2-proxy session cookie, which forwards the Authelia access token to the backend APIs
3. Backends validate access tokens JWKS-first against Authelia, with introspection fallback for opaque tokens; authorization is scope-based (e.g. `read:energy`, `read:temperature`, `write:settings`)
4. Authelia is config-as-code only (no admin UI) — all clients, scopes, and access control live in `gitops/apps/authelia/`

See `docs/AUTHENTICATION.md` for complete details.

### Data Pipeline
```
IoT Device → MQTT (Mosquitto) → Redpanda (via mqtt-kafka-bridge) → TimescaleDB (via Redpanda Connect sink)
                                                                    ↓
                                                              homelab-api (REST)
                                                                    ↓
                                                              heatpump-web (SPA)
```

### Write Paths to Devices

- **Primary**: `heatpump-web` → `homelab-settings-api` (REST + outbox) → MQTT → device. DB is updated atomically with the outbox entry; the outbox processor publishes to MQTT and tracks delivery. Used for all UI-driven mutations.
- **Plug command confirmation loop**: a plug command is only `confirmed` when the device echoes the matching state back (Tasmota `stat/+/POWER` → `homelab-plug-telemetry` → outbox processor). Unconfirmed commands are republished after `CONFIRM_TIMEOUT_SECS` up to `max_retries`, then marked `failed` (monitoring alerts on failed rows). A new command supersedes older undelivered ones for the same plug. Commands are idempotent (level-triggered ON/OFF), which is what makes at-least-once republish safe.
- **Desired state**: `power_plugs.desired_status` records intent (set by toggle, scheduler, or reconcile-adoption); `status` is the reported state from telemetry. A reconciler task in `homelab-settings-api` re-issues commands (source `reconcile`) while they disagree. The plug scheduler runs on `TZ=Europe/Stockholm` and tracks `last_fired_at`, so missed fires catch up after restarts instead of being skipped.
- **Exception — `homebridge`**: HomeKit/Siri commands publish directly to Mosquitto (`cmnd/{plug_id}/POWER`, `thermiq_heatpump/write`) without going through `homelab-settings-api`. DB state stays consistent because the device echoes its new state on the telemetry topic, which `mqtt-kafka-bridge` already forwards to Redpanda → TimescaleDB. The Kafka consumer adopts such external state changes as the new desired state (transition echoes from `stat/+/POWER` override even a recent failed command; periodic `tele/+/STATE` echoes never override an unconverged command), so the reconciler never fights Siri. Accepted tradeoff for homelab scale: avoids a custom Homebridge plugin and Authelia service-account JWT in exchange for losing per-command audit in the outbox table.

### Backup Strategy
- **TimescaleDB**: Daily backup at 2 AM to S3
- **homelab-settings PostgreSQL** and **Backstage PostgreSQL**: have their own backup CronJobs to S3
- **gasa PostgreSQL**: daily backup at 2:45 AM to S3 (two-container CronJob: postgres dump init container + aws-cli upload sharing an emptyDir)
- **granbok**: daily at 03:30 UTC to its own bucket `s3://k12n-granbok-backups/granbok/` (versioning + object lock, Governance 8 years; backup key cannot delete). `db/<ts>/granbok.dump` (pg_dump custom) + `completed-at`, and `documents/` (content-addressed sync). Alerts: `GranbokBackupFailed`, `GranbokBackupStale` (>36h), `GranbokBackupNeverSucceeded`
- Authelia has no external identity database to back up — its users live in a sealed-secret file backend (in Git) and session/storage state is local
- Backups use pg_dump + gzip compression
- Stored in separate S3 prefixes

## Code Preferences

### General
- Never use emojis unless explicitly requested
- Follow conventional commits format
- Keep solutions simple - avoid over-engineering
- Don't add features beyond what's requested
- Only add error handling at system boundaries

### Git Workflow

**CRITICAL - Development Workflow**:
1. **Always create feature branches** - Never commit directly to `main`
2. **Create Pull Requests** - Push feature branch and create PR on GitHub
3. **AI Architectural Review** - PRs are automatically reviewed by an AI agent that checks for:
   - Compliance with architectural rules in CLAUDE.md
   - Code quality and best practices
   - Database migration issues
   - Security concerns
4. **User merges PRs** - I (the user) will merge the PR after reviewing the AI feedback

**Feature Branch Workflow**:
```bash
# Create feature branch
git checkout -b feature/descriptive-name

# Make changes and commit
git add -A
git commit -m "$(cat <<'EOF'
type: description

Detailed explanation...

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"

# Push and create PR
git push -u origin feature/descriptive-name
gh pr create --title "Title" --body "Description"

# User will merge after AI review
```

**Commit Message Format**:
- **IMPORTANT**: Always use multi-line HEREDOC for commit messages
- Follow conventional commits: `type: description`
- Include detailed explanation of changes
- Always include Claude Code footer

**Other Rules**:
- Main branch: `main`
- Use `kubectl` (not `k` alias)
- Never force push to `main`

### Sealed Secrets
`kubeseal` runs **locally in the claude-box** against the active kubectl context — it
reaches the sealed-secrets controller through the Kubernetes API, so **no SSH to a node is
needed** (the old `p1.local` flow is retired). Create sealed secrets directly and commit
the resulting `*-sealed.yaml`. Guidelines:
1. Run the snippet below locally (kubectl context = the homelab cluster). Never commit a
   plain (unsealed) `Secret` or raw secret values.
2. For secrets that depend on values only the user has (e.g. an Apple APNs `.p8` key), ask
   the user to provide the file + non-secret identifiers, then seal it.
3. Sealed secret creation format:

```bash
kubectl create secret generic <secret-name> \
  --namespace=<namespace> \
  --from-literal=KEY1=value1 \
  --from-literal=KEY2=value2 \
  --dry-run=client -o yaml | \
kubeseal \
  --namespace <namespace> \
  --controller-name sealed-secrets \
  --controller-namespace kube-system \
  --format=yaml > <secret-name>-sealed.yaml
```

`kubeseal` fetches the controller cert automatically via the API; add `--fetch-cert` once
to cache it locally for offline sealing if needed.

### Database Migrations

**CRITICAL**: Database migrations are managed through GitOps using Kubernetes Jobs. **NEVER** run migrations manually using `kubectl exec`.

**Migration Locations**:
- **TimescaleDB**: `gitops/apps/timescaledb/migrations/`
- **Homelab Settings (PostgreSQL)**: `gitops/apps/homelab-settings/migrations/`
- **Authelia**: no database migrations — identity/config is config-as-code in `gitops/apps/authelia/`

**Migration Workflow**:
1. **Create migration file** in the appropriate directory:
   ```sql
   -- Migration: XXX_descriptive_name
   -- Description: What this migration does

   \c database_name  -- For TimescaleDB only

   -- Your migration SQL here
   ALTER TABLE table_name ADD COLUMN new_column type;

   -- Record migration
   INSERT INTO schema_migrations (version, name)
   VALUES (XXX, 'descriptive_name')
   ON CONFLICT (version) DO NOTHING;
   ```

2. **Update kustomization.yaml** to include the new migration file:
   - **TimescaleDB**: Edit `gitops/apps/timescaledb/kustomization.yaml`
   - **Homelab Settings**: Edit `gitops/apps/homelab-settings/kustomization.yaml`

   Add the new migration file to the `configMapGenerator` section:
   ```yaml
   configMapGenerator:
     - name: timescaledb-migrations  # or postgres-migrations
       files:
         - migrations/001_initial_schema.sql
         - migrations/002_fix_energy_hourly.sql
         - migrations/XXX_your_new_migration.sql  # ADD THIS LINE
         - migrations/run_migrations.sh
   ```

   **CRITICAL**: If you forget this step, FluxCD will NOT sync the migration file to the cluster and the migration will NOT run.

3. **Commit and push** to feature branch - migration files are part of GitOps
4. **Create PR** - AI agent will review migrations
5. **After merge** - FluxCD will automatically sync the updated ConfigMaps
6. **Manually restart migration jobs** to apply the new migrations:
   ```bash
   kubectl delete job -n timescaledb timescaledb-migration
   kubectl delete job -n homelab-settings postgres-migration
   ```
7. **Verify migration** completed successfully:
   ```bash
   kubectl logs -n timescaledb job/timescaledb-migration
   kubectl logs -n homelab-settings job/postgres-migration
   ```

**Migration File Naming**:
- Use sequential numbers: `001_`, `002_`, `003_`, etc.
- Descriptive name: `add_integral_to_heatpump.sql`
- Full example: `004_add_integral_to_heatpump.sql`

**Schema Migrations Table**:
- **TimescaleDB**: `schema_migrations (version, name)`
- **Homelab Settings**: `schema_migrations (version, name, applied_at)`

**NEVER DO THIS**:
```bash
# ❌ WRONG - Manual migration execution
kubectl exec -n timescaledb pod -- psql -U postgres -d telemetry -c "ALTER TABLE..."
```

**DO THIS INSTEAD**:
```bash
# ✅ CORRECT - GitOps migration workflow
1. Create migration file in gitops/apps/timescaledb/migrations/
2. Commit to feature branch
3. Create PR and wait for AI review
4. User merges PR
5. FluxCD automatically runs migration Job
```

### Kubernetes Operations

Use `kubectl` directly for all Kubernetes operations.

### Deployment Workflow
**IMPORTANT**: After certain changes, deployments must be manually restarted.

1. **After GitHub Actions builds**: When a new application image is built and pushed to GHCR, Kubernetes doesn't automatically detect it.

2. **After ConfigMap updates**: When ConfigMaps are modified via GitOps, pods don't automatically reload.

**Example workflow**:
```bash
# 1. Wait for GitHub Actions to complete
gh run watch

# 2. Restart deployment
kubectl rollout restart deployment/homelab-api -n homelab-api

# 3. Check rollout status
kubectl rollout status deployment/homelab-api -n homelab-api
```

**Note**: k3s pulls images directly from GHCR, so no manual image import is needed (unlike k3d).

### Docker
**REQUIRED**: All Dockerfiles must implement layered builds with dependency caching.

**Multi-stage builds**:
- Separate dependency installation from source code compilation
- Cache dependency layers to speed up rebuilds
- Only rebuild when dependencies change (Cargo.toml, package.json, etc.)

**Example - Rust applications**:
```dockerfile
# Build stage
FROM rust:1.83 AS builder

WORKDIR /app

# Copy manifests first to cache dependencies
COPY Cargo.toml Cargo.lock ./

# Build dependencies with dummy source files
# IMPORTANT: For lib+bin crates, create both lib.rs and main.rs
RUN mkdir src && \
    echo "pub fn lib_dummy() {}" > src/lib.rs && \
    echo "fn main() {println!(\"if you see this, the build broke\")}" > src/main.rs && \
    cargo build --release && \
    rm -rf src

# Copy actual source code
COPY src ./src

# Build the actual application (dependencies already cached)
RUN touch src/main.rs && cargo build --release
```

**Notes**:
- Always create both `lib.rs` and `main.rs` dummies for Rust projects (handles both lib+bin and bin-only crates)
- Binary-only crates will ignore lib.rs, but lib+bin crates will fail without it
- The `touch` command forces rebuild of the actual code while reusing cached dependencies

**Example - Node.js/TypeScript applications**:
```dockerfile
# Build stage
FROM node:20 AS builder

WORKDIR /app

# Copy package files first to cache npm install
COPY package.json package-lock.json ./

# Install dependencies (cached layer)
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build
```

**Benefits**:
- First build: ~30 minutes (builds everything)
- Subsequent code-only changes: ~5 minutes (reuses dependency cache)
- Reduces CI/CD time and costs

### Rust/Backend (homelab-api)
**ARCHITECTURAL RULE - READ ONLY**:
- homelab-api is a **read-only REST API** for serving data from TimescaleDB
- **NEVER** create database write operations (INSERT, UPDATE, DELETE)
- **NEVER** add Redpanda/Kafka consumer logic
- Purpose: Query and serve existing telemetry data only
- Data writes are handled exclusively by the Redpanda Connect sink in ns `timescaledb`

**Code Guidelines**:
- Run `cargo fmt` before committing
- Use Axum for REST APIs
- JWT validation for authentication
- sqlx for database access (SELECT queries only)
- No over-engineering - direct implementations

### TypeScript/Frontend (heatpump-web)
- React with TypeScript (strict mode)
- TanStack Query for data fetching
- Recharts for data visualization
- No unused variables (lint will fail)

### Database
- TimescaleDB for time-series data
- Use continuous aggregates for summaries
- Always use transactions for multi-step operations

### Testing Philosophy

**Pragmatic Homelab Approach**: Test critical paths that could cause data loss, security issues, or system downtime. Manual testing is acceptable for UI and non-critical flows.

#### What to Test

**CRITICAL (must have tests)**:
- **Data writes**: the Kafka → TimescaleDB sink pipeline
- **Authentication**: JWT validation in all APIs
- **Message processing**: Kafka consumer logic (deserialization, business rules)
- **Database migrations**: Schema changes must be validated

**IMPORTANT (should have tests)**:
- **API contracts**: REST endpoints returning correct data shapes
- **Settings mutations**: homelab-settings-api state changes
- **Time-series queries**: TimescaleDB aggregations and date ranges

**OPTIONAL (manual testing OK)**:
- Frontend components and styling
- Dashboard visualizations
- Non-critical UI flows

#### Testing Guidelines

**Rust services**:
- Unit tests for business logic (parsing, validation, transformations)
- Integration tests for external systems using testcontainers (PostgreSQL, Redpanda)
- Run tests in CI - builds must pass tests before image push

**TypeScript/Frontend**:
- Tests for critical user flows only (login, data fetching)
- Manual testing acceptable for UI components

**CI/CD**:
- GitHub Actions runs tests before building images
- Failing tests block deployment
- Manual testing during staging (port-forward to cluster)

**Test data**:
- Use fixtures for known sensor payloads (Shelly H&T messages)
- Testcontainers for isolated DB/Kafka environments
- Never test against production TimescaleDB

#### When Tests Run

- **Pre-push**: Optional (developer choice)
- **CI**: Required for all Rust services
- **Pre-deployment**: Manual smoke test after image restart

### AI Architectural Review

**Purpose**: Automated guardrails for developers (including AI assistants) to ensure code quality and architectural compliance.

All PRs are automatically reviewed by an AI agent (model set in `tools/arch-review/review_pr.py`) that acts as a **senior architect**. The agent:
- **Reviews against CLAUDE.md rules** - Checks compliance with all architectural principles in this document
- **Posts detailed feedback** - Summary comment with violations, suggestions, and rationale
- **Blocks merge on violations** - Critical issues prevent PR merge until fixed
- **Re-reviews automatically** - Updates review when PR is updated with new commits
- **Provides educational feedback** - Explains why certain patterns are preferred

**What gets reviewed**:
- **Code changes**: Database operations (read-only API enforcement), auth patterns, over-engineering detection
- **Dockerfiles**: Layered builds, dependency caching, security best practices
- **Tests**: Coverage for critical paths (data writes, auth, message processing)
- **GitOps configs**: Sealed secrets usage, resource limits, FluxCD best practices
- **Database migrations**: Proper migration structure, schema_migrations table updates
- **Git workflow**: Feature branches, commit message format, PR descriptions

**Review workflow**:
1. Push commits to feature branch
2. Create PR on GitHub
3. AI agent automatically reviews within minutes
4. Address feedback by pushing new commits
5. AI re-reviews automatically
6. User merges after approval

This ensures high code quality even when working with AI coding assistants. The AI agent acts as a **guardrail** to catch common mistakes and enforce best practices.

See `docs/ARCH_REVIEW.md` for complete details.

### CI Checks and Dependency Updates

- **Manifests**: `scripts/validate-gitops.sh` renders every path Flux reconciles and validates it with kubeconform. Run it with `make lint`; it also runs as a prek hook and in the `Validate` workflow on every PR.
- **Hooks**: `.pre-commit-config.yaml` (prek) runs gitleaks, actionlint, zizmor, shellcheck, shfmt and the Renovate config validator on changed files. `make hooks` runs them against `origin/main`.
- **Rust services**: the shared test workflow (`.github/workflows/_rust-test.yml`) denies compiler and clippy warnings and unused dependencies, and runs `cargo audit`. Advisories that cannot be fixed are ignored with a reason in the app's `.cargo/audit.toml`.
- **New app**: add a workflow that calls `_rust-test.yml` (Rust) and `_docker-multiarch.yml`, a directory `gitops/apps/<app>/` with a `kustomization.yaml`, and a Flux Kustomization in `gitops/clusters/homelab/apps.yaml`. There are no kustomize overlays.
- **Workflows**: pin every action to a commit SHA, reference in-repo workflows as `uses: $/.github/workflows/...`, set `permissions` explicitly and `persist-credentials: false`.
- **Renovate** (`renovate.json`) opens dependency PRs weekly. Do not hand-bump versions it tracks unless fixing an advisory.

## Common Commands

### FluxCD

**Reconcile kustomization** (after GitOps push):
```bash
flux reconcile kustomization <app-name>
```

**Check Flux status**:
```bash
flux get kustomizations
```

**Suspend during maintenance**:
```bash
flux suspend kustomization <app-name>
```

**Resume after maintenance**:
```bash
flux resume kustomization <app-name>
```

### Kubernetes

**View logs**:
```bash
kubectl logs -n <namespace> deployment/<app-name>
```

**Restart deployment**:
```bash
kubectl rollout restart deployment/<app-name> -n <namespace>
```

**Check rollout status**:
```bash
kubectl rollout status deployment/<app-name> -n <namespace>
```

**Describe deployment**:
```bash
kubectl describe deployment/<app-name> -n <namespace>
```

**Get pods**:
```bash
kubectl get pods -n <namespace>
```

**Exec into pod**:
```bash
kubectl exec -it -n <namespace> <pod-name> -- /bin/sh
```

**Port forward**:
```bash
kubectl port-forward -n <namespace> deployment/<app-name> 8080:8080
```

### GitHub Actions
```bash
# List workflow runs
gh run list

# Watch workflow
gh run watch
```

## File Structure

```
gitops/
├── clusters/homelab/   # Flux entrypoint: one Flux Kustomization per app
├── apps/<app>/         # One plain kustomize directory per app (no base/overlay split)
└── infrastructure/
    └── controllers/    # Infrastructure controllers (Flux, Traefik, etc.)

applications/           # Source for the in-house services (Rust, React, Python)
.github/workflows/      # One workflow per app; _rust-test.yml and _docker-multiarch.yml are shared
scripts/                # validate-gitops.sh (manifest validation), rerun-postgres-migration.sh
docs/                   # Architecture, authentication, backups, runbooks
```

## Recent Changes

- Fixed the 12-08 AppArmor fix: the profile was named `k3s-runc`, but containerd's container profile only accepts signals from peers named `runc` or `unconfined`, so runc could not stop any container (`unable to signal init: permission denied`, pods stuck in Terminating) on every node since 2026-12-08. Only RollingUpdate replacements hid it; a StatefulSet or Recreate rollout would have hung. The profile in `ansible/roles/common/files/k3s-runc` is now named `runc`, covers `/usr/{bin,sbin}/runc` and k3s's runc, and Ubuntu's own `runc` profile is disabled (`/etc/apparmor.d/disable/runc`). Applied on all nodes; verified after a reboot that pods stop and that signals inside a container still work. m720q was rebooted onto kernel 7.0.0-48 the same morning (2026-12-15)
- pi0 reinstalled with Ubuntu 24.04.5 LTS (new SD card, written from pi1's card slot with cloud-init for static .210; the old 26.04 card is kept as fallback) so both Pis run the same OS. On a fresh Pi, the first Ansible run can stall on apt while first-boot jobs hold the lock, and SSH multiplexing dropped during the ufw tasks; `ANSIBLE_SSH_ARGS="-o ControlMaster=no"` got through (2026-12-15)
- pi1 reinstalled with Ubuntu 24.04.5 LTS on NVMe and rejoined as agent. Bisection on the same hardware: Ubuntu 26.04 raspi (7.0) oopsed on ~9 of 10 boots; Raspberry Pi OS 13 (6.18) from SD with and without the NVMe, and Ubuntu 24.04.5 (6.8.0-1064-raspi) from SD with the NVMe, each survived 5/5 boots. A new PSU changed nothing. So the trigger is Ubuntu 26.04's raspi stack on the Pi 5, not the hardware. The k3s-runc AppArmor profile now uses `abi/4.0` without `@{exec_path}` so it loads on 24.04 too. Do not upgrade pi1 to 26.04 until that is fixed (2026-12-13)
- pi1 (Pi 5) hits a kernel oops (write to `ffff000000000000`) 1-3 min after most boots, on every kernel tried (7.0.0-1009, -1017, -1024 raspi) and regardless of the AppArmor sysctl or k3s (it also crashes with k3s disabled). A boot that survives that window stays up for days, which is why 1009 first looked like a fix. pi0 is not affected. Suspected hardware or a boot-time race on pi1 (NVMe/PCIe, board, power supply); under investigation. pi1 is cordoned and powered off since 2026-12-11, so Longhorn volumes run on m720q's copy only (degraded). Only 7.0.0-1009-raspi is installed on pi1 and the `linux-raspi` meta packages are removed, so it gets no automatic kernel upgrades (2026-12-11)
- Database workloads (granbok, gasa, homelab-settings, backstage postgres and timescaledb) moved from Deployment to StatefulSet, so a replacement pod never starts while the old one still uses the RWO volume. Use `statefulset/<name>` (pod `<name>-0`) instead of `deploy/<name>` (2026-12-08)
- Incident 2026-12-04..08: after an m720q power loss, kernel 7.0.0-44 plus Ubuntu's `kernel.apparmor_restrict_unprivileged_unconfined=1` blocked signals inside containers, so granbok and gasa PostgreSQL hung for 3.5 days. Cause: Ubuntu's `/etc/apparmor.d/runc` only covers `/usr/{bin,sbin}/runc`, while k3s runs its own runc from `/var/lib/rancher/k3s/data/*/bin/runc`, so container profiles get stacked. Fixed with the AppArmor profile `ansible/roles/common/files/k3s-runc` (installed on all nodes by the `common` role; first named `k3s-runc`, which broke stopping containers until it was renamed `runc` on 2026-12-15), so every node runs Ubuntu's default sysctl again; the temporary sysctl override is removed. Added the `DatabaseDown` alert and set pihole to `Recreate` (2026-12-08)
- Upgraded granbok to 0.14.0 (schema v28 -> v29): first fiscal year for new companies, receipt reader remark on proposals, agent Slack integration can be turned off (`GRANBOK_AGENT_SLACK_ENABLED`, default on); no config changes (2026-12-02)
- Upgraded granbok to 0.13.0 (schema v25 -> v28): invoicing (customers, products, invoices with PDF and credit invoices, payment from the statement, drafts in the assistant chat) and a new web layout; no config changes (2026-11-27)
- Upgraded granbok to 0.12.0 (schema v24 -> v25): the assistant chats in the iOS app, chat history kept in the core; no config changes (2026-11-25)
- Upgraded granbok to 0.11.0: scanned PDF receipts, open-period dates for receipts in locked periods, app reports, mobile web; no config or schema changes (2026-11-25)
- Upgraded granbok to 0.10.0 (schema v15 -> v23): agent works per linked chat, mailbox moved to the core, iOS app API `/app/v1` (Authelia client `granbok-app`), APNs push via `granbok-push`, per-task agent models (2026-11-25)
- Upgraded granbok to 0.5.0: web login moved to Authelia OIDC (client `granbok`, user `bo` in group `granbok`), schema migrated to v15 with role `granbok_app` and row level security (2026-11-20)
- Repo cleanup: flattened `gitops/apps` (no kustomize base/overlay), removed the unused ARC runners, heatpump-web-leptos, mqtt-generator and old plans/scripts; added manifest validation + prek hooks, shared CI workflows with strict lints, and Renovate (2026-11-17)
- Deployed granbok 0.4.0 (bookkeeping, LAN-only) with nightly object-locked backup to AWS; added `longhorn-retain` StorageClass; ClusterIssuers now select by `dnsZones: k12n.com` (2026-11-13)
- Added Pi-hole metrics (pihole-exporter sidecar + PodMonitor via the mojo2600 chart) and a Grafana "Pi-hole" dashboard in the Homelab folder (2026-09-25)
- Hardened gasa backup CronJob against dump retries leaving multiple files in the shared emptyDir (2026-08-21)
- m720q BIOS updated M1UKT45A (2019) → M1UKT78A (2025-12) to address the intermittent POST fan fault; original fan kept to test the firmware-fix theory. Node was drained for the update 2026-08-14 and uncordoned 2026-08-21 (2026-08-21)
- Added körschema module to gasa: 30-lesson driving curriculum, seed SQL generated from `docs/korschema-spec.md` (2026-08-06)
- Deployed gasa booking app at `https://gasa.k12n.com` (gasa-api, gasa-web, dedicated PostgreSQL + S3 backup) (2026-08-02)
- Deployed Minecraft server on m720q (2026-07)
- Migrated cluster from two Raspberry Pis to CIS-hardened m720q control-plane + pi0/pi1 agents; see `docs/MIGRATION_M720Q.md` (2026-07)
- Migrated OIDC provider from Authentik to Authelia (`https://auth.k12n.com`, config-as-code, file user backend); Authentik fully removed (2026-06-18)
- Renamed heatpump-settings to homelab-settings (namespace, database, services, images) (2026-02-03)
- Deployed homelab-settings-api service with separate Kafka consumer group (2026-01-11)
- Replaced Redpanda operator with rpk-based topic management (Job in redpanda-v2 namespace) (2026-01-11)
- Created comprehensive TechDocs for redpanda-v2 with Backstage integration (2026-01-11)
- Removed redpanda-operator and redpanda-system namespace (2026-01-11)
- Added temperature API endpoints and 24h chart (2025-12-30)
- Created authentication documentation (2025-12-30)
- Added Authentik PostgreSQL backup CronJob (2025-12-30)
- Fixed mqtt-kafka-bridge configuration for Shelly sensor (2025-12-30)

## Notes

- Don't commit `node_modules/` (already in .gitignore)
- Cloudflare Tunnel handles TLS termination
- Internal cluster traffic uses HTTP
- **CORS Configuration**: Traefik CORS middleware (`gitops/apps/traefik-middlewares/cors.yaml`) allows:
  - `https://homelab.k12n.com`
  - `http://localhost:5173`
  - `http://localhost:8080`
- **CORS Preflight**: A dedicated Traefik route handles OPTIONS requests for `/api/*` paths at priority 210, ensuring preflight requests succeed without requiring Authorization headers
