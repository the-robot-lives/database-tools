# database-tools

〚📁:98db377e-6da1-5e7b-9810-231b9707bd3b〛 README.md :: Entry point — what/why, install, config, usage, and how the tools work.

**Repo:** https://github.com/the-robot-lives/database-tools

Liquibase migration shells, database provisioning, and TimescaleDB snapshot helpers for the Noizu Kubernetes fleet.

## What

Bash CLIs that wrap Liquibase and direct database administration against databases running in the cluster — reached through kubectl port-forwards with credentials pulled from Kubernetes Secrets. "Liquibase owns the schema" is a monorepo-wide rule; these tools are how agents and humans run it.

## Why

Every portfolio app's schema migrations go through Liquibase, but Liquibase itself is awkward to drive against a cluster-hosted Postgres/MySQL: you need a port-forward, the right secret keys, the right changelog path, and a container or local install. These tools encode that wiring per target in `infra-config.yaml` so a migration is one command (`liquibase-shell <target> -- update`) instead of a checklist. `provision-db` and the SQL templates cover the surrounding admin work (migration users, PgBouncer auth).

## Getting Started

Prerequisites:

- `kubectl` with cluster access
- `liquibase` CLI, or Docker Desktop (the `liquibase/liquibase:4.29` image is the fallback)
- `yq` for config parsing; `nc` for port-forward readiness checks
- `psql` / `mysql` for `--shell` direct-DB mode (optional)

```bash
make install    # liquibase-shell, liquibase-update, provision-db (symlinked),
                # tsdb-snapshot -> ~/.local/bin
make test       # placeholder (no-op)
```

Also installed by the monorepo root `make install-utilities`. Migrations land via this tooling in repos/changelogs — deployment itself is CI/CD-driven; run `liquibase-shell` after changelog changes merge.

## Usage

```bash
liquibase-shell                          # prompt for a target
liquibase-shell start-app                # interactive Liquibase menu
liquibase-shell start-app -- status      # pass through Liquibase commands
liquibase-shell start-app -- update-sql
liquibase-shell start-app --shell        # connection shell (env vars exported)
liquibase-shell shared-postgres -- --changelog-file=/path/to/changelog.yaml status

liquibase-update                         # legacy one-shot Liquibase update Job
tsdb-snapshot                            # create/manage TimescaleDB snapshots
stage-db-refresh --tag vN [--dry-run]   # re-clone stage-gnp-timescaledb from prod (guards stage-only Liquibase)
stage-db-overrides [--apply|--check]    # reapply stage DB state after a prod→stage clone (dry-run default)
```

Non-interactive / agent use:

```bash
liquibase-shell --yes therobotplans -- status          # skip destructive confirms
LIQUIBASE_ASSUME_YES=1 liquibase-shell therobotplans -- update
```

## Configuration

Targets come from the resolved `infra-config.yaml` / `.infra-config.yaml` (override with `LIQUIBASE_CONFIG`). First non-empty of `liquibase_targets` / `databases` wins. A target names the k8s service to port-forward, the secret keys for credentials, and optionally the changelog:

```yaml
liquibase_targets:
  start-app:
    namespace: data-ns
    service: svc/shared-postgres
    remote_port: 5432
    local_port: 54320
    db_type: postgresql
    db_name: startapp
    schema: public
    secret_name: data-postgres-secrets
    username_key: STARTAPP_DB_USER
    secret_key: STARTAPP_DB_PASSWORD
    safety: destructive
    changelog_dir: incubator/start-app/backend/db
    changelog_file: changelog/db.changelog-master.yaml
```

`username_key_fallbacks` / `secret_key_fallbacks` list alternates. Instance-level targets (e.g. `shared-postgres`) may omit a changelog and become connection shells unless `--changelog-file` is supplied.

## How It Works

- `liquibase-shell` opens the kubectl port-forward, waits on it (`nc`), pulls credentials from the named Secret, and either drives Liquibase (local CLI or Docker fallback) or exports `LB_DEFAULTS_FILE`, `PG*`/connection env, and `LB_CHANGELOG_PATH`/`LB_CHANGELOG_DIR` for `--shell` mode while keeping the forward alive.
- SQL templates — `bin/pgbouncer-auth-setup.sql` (PgBouncer auth) and `bin/sql/create-migrate-user.sql` (migration user) — are copy-and-customize, not auto-executed.

## Repo Layout

- `bin/` — the tools plus SQL templates
- `docs/` — PROJ-ARCH/HOWTO/LAYOUT notes

## stage-db-overrides — post-clone stage state

`bin/stage-db-overrides` reapplies stage-intended DB state after every
prod→stage clone (Keith directive 2026-12-29; QA login spec by gnp-qa-1):

1. `flag_toggling` — PayPal/DAF/wallet flags (`Donation`, `google_apple_pay`,
   `daf_payments`, `daf_proposals`, `ppgf_tip_single_payee`) forced CLOSED by
   default (Selvage 2026-12-30: stage is still on LIVE PayPal — a clone that
   reopens the donation surface must not be able to take real payments).
   Opening them requires `STAGE_DB_OVERRIDES_PAYMENTS=open`, which refuses to
   run unless the LIVE cluster proves
   `PPGF_ENDPOINT=https://api-m.sandbox.paypal.com` as a plain env value on
   gnp-backend, gnp-celery-worker, gnp-celery-beat AND gnp-go-api (a
   secretRef value is not proof; anything unreadable is refused).
2. `django_celery_beat_periodictask` — every DB-registered scheduled job disabled
   (a clone carries PROD's enabled jobs).
3. Optional fixed test logins (`STAGE_DB_OVERRIDES_SEED_LOGINS=1`):
   `stage-test-staff` (non-super role) and `stage-test-org-manager` (manager
   of org `996247543`, Vet Tix) — emails at `stage-test.greatnonprofits.org`.
   The super-admin login is OPT-IN (`STAGE_DB_OVERRIDES_SEED_SUPERADMIN=1`,
   off by default — Keith approved staff + manager only) and refuses to run
   without its own password. Tokens are NOT seeded; first login issues them.
4. Mail safety (Selvage 2026-12-30; go-api `internal/mail` reads these rows):
   `app_setting` `email.recipient_domains` forced to the knob value — default
   `[]` (EMPTY: after a clone NOTHING can receive stage mail until Keith
   narrows the list; earlier drafts defaulted to `greatnonprofits.org` +
   `noizu.com`, superseded by Selvage's stricter default; pass extras
   explicitly via `STAGE_DB_OVERRIDES_MAIL_DOMAINS`),
   `email.cc_rules` emptied, and every cloned `email_outbox` row in
   `queued`/`sending` marked `cancelled` — so stage never replays production
   mail, not even to our inboxes. Production's recipient list must never carry
   over; `--check` fails on anything else.
5. Audit-only: PayPal/Chariot endpoints and outgoing email credentials are
   ENV/chart-owned, not DB rows (`--with-k8s` additionally reads
   `PPGF_ENDPOINT` off the stage deployments, URLs only).

Safety model: refuses to run unless it proves the target is `gnp-stage-db`
(name proof via `current_database()`; host proof = kubectl exec of psql inside
pod `gnp-staging/stage-gnp-timescaledb-0` over its unix socket with peer auth
— the container's `POSTGRES_PASSWORD` is rotated and does NOT authenticate
over TCP). Default kubectl context `gnp` (knob
`STAGE_DB_OVERRIDES_KUBECTL_CONTEXT`; this machine's default context is
`noizu`). A custom `STAGE_DB_OVERRIDES_PSQL` executor downgrades proof to
LOCAL-TEST grade (name proof only) for throwaway local DBs — `--prod` is
never accepted and `gnp-prod-db` is refused outright. Dry run is the default;
`--apply` runs all mutations in one transaction and writes a
`stage_db_overrides_log` ledger row (flags, seed bits, `payments`,
`mail_domains`, `outbox_cancelled`).

Credentials: passwords arrive via env only (`STAGE_DB_OVERRIDES_{STAFF,SUPERADMIN,MANAGER}_PASSWORD`),
exported by the operator from the secrets store; the repo carries env names,
never values. Hashes are computed with Django's `pbkdf2_sha256` before any SQL
is built and are redacted in plan previews.

Hook into the clone: `STAGE_DB_REFRESH_OVERRIDES=1 stage-db-refresh --tag vN`
runs `stage-db-overrides --apply` after promotion and BEFORE KEDA is
re-enabled, so a failed override leaves services scaled to zero instead of
starting against an unsafe clone. Verify any time with `stage-db-overrides --check`
(exit 1 = something is still live/wrong). `--check` ALWAYS proves the
org-manager claim state (gnp-qa-1 2026-12-30: `users_organizations` must hold
EXACTLY one `approved=1,display=1` row for manager × org `996247543` — the
table has no unique constraint and duplicates double-count in `is_claimed`).

Schema note: on stage ALL app tables live in schema `dbgnp_gnp` (only
`django_celery_beat_periodictask` is in `public`); `search_path` resolves
unqualified names on both stage and a `public`-schema local fixture, so the
SQL is written unqualified throughout.

Tested on a throwaway local Postgres only (fixture flags/celery/roles/logins
plus mail tables with a prod-sim carryover — donor-domain allowlist,
non-empty `cc_rules`, 2 replayable outbox rows + 1 `sent` row: plan shows the
3 mail mismatches; apply replaces the allowlist order-insensitively, empties
`cc_rules`, cancels exactly the 2 replayable rows and leaves `sent` alone;
`--check` green after apply; invalid `STAGE_DB_OVERRIDES_MAIL_DOMAINS` JSON
refused; `STAGE_DB_OVERRIDES_PAYMENTS=open` refused under `--local-test`;
bogus `STAGE_DB_OVERRIDES_PAYMENTS` values refused; default run leaves all
five payment flags closed (missing row inserted closed); re-apply after the
payments layer stays green; missing-password gate refuses BEFORE any mutation; idempotent
re-apply; prod-name refusal; name-mismatch refusal; role-1 refusal; preview
redaction; superadmin opt-in refusal mutating nothing; seeded check green;
duplicate-claim-row check failure; ledger `mail_domains`+`outbox_cancelled`
bits). Not yet run against a real stage clone — that rehearsal is Keith's,
with real PayPal sandbox keys.

