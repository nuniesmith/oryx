# AGENTS.md — oryx

Service-deployment repo for **oryx**, the trading-bot host (headless dev server, Tailscale 100.113.72.63): docker compose + CI/CD describing how the FKS stack and the BTC recorder run on the box. Application code lives in its own repos (`fks`, `fks-spawner`, `btc`, …); following the freddy/sullivan/princess split, this repo only describes how it runs here.

## Shared context

Read the shared agent context first: `soul.md` and `memory.md` (especially §1, §5, §7) in the [agents repo](https://github.com/nuniesmith/agents).

## Rules

- Markdown and `docs/**` are `paths-ignore`d in `ci-cd.yml`. The FKS deploy (`fks-deploy.yml`) runs **only by dispatch** — a change to it is not a reason to redeploy.
- The `check-*.yml` workflows are diagnostics for the FKS/JANUS services on this host. Known open item: `check-janus-bridge-service.yml` has a hardcoded literal where `${{ secrets.TAILSCALE_OAUTH_SECRET }}` belongs (see memory.md §5) — the corrected file needs pushing and one manual dispatch to confirm polling.
- **Never `docker volume prune` on oryx**: it would take the FKS volumes and `lifeos_db_data`.
- This host runs the live crypto bot (inside FKS) and the BTC recorder. Real-money and data rules from memory.md §4/§7 apply to anything deployed from here: verify the service on the box after a deploy, never trust the workflow checkmark alone.
- Secrets for this host's GitHub Actions are documented in the fks repo's `docs/GITHUB_SECRETS.md`. Never print secret values; presence and length only.
