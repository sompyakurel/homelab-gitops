# homelab-gitops

GitOps source of truth for the homelab k3s cluster.
ArgoCD watches this repository and keeps the cluster matching it.

- `apps/nginx` — demo web server: 2 replicas, reachable on port 30080 of any node

## Ghar backend — staging

- `apps/ghar-backend` — Ghar backend (FastAPI) staging deployment, namespace `ghar-staging`, NodePort **30081** (`http://192.168.1.21:30081/health`)
- Image `ghcr.io/sompyakurel/ghar-backend`, built by GitHub Actions in `sompyakurel/ghar` on push to `master` (`backend/**`), tagged `:staging` + `:sha-<commit>`. The Deployment pins a `:sha-<commit>` tag so ArgoCD syncs a known image.
- Own empty SQLite database on a 1Gi local-path PVC (`ghar-data`, `/data/leaderboard.db`) — staging never touches the production database on Fly.
- Secrets (`ghar-backend-secrets`, created by hand, never in git): fresh `BOARD_UPLOAD_TOKEN` + Stripe **TEST** key only. Resend, Google, Anthropic and AWS keys are never set in staging — the app fails closed without them (Ask Bhunte 503, sign-in email 502, Google sign-in 503).
- Board uploads land in `app/static/board/` inside the container (ephemeral by design — a pod restart clears them).

### Rollback drill (2026-11-30)

- Pinned the image to a nonexistent tag (`sha-0000000`) and pushed: ArgoCD synced it, the pod failed to pull the image, `/health` went down.
- Reverted with `git revert` and pushed: ArgoCD synced the revert, the pod recovered on the good image, `/health` returned `{"status":"ok","version":"staging-1"}` with data intact on the PVC.
- Proves the GitOps loop end to end: code → Actions build → SHA pin in git → ArgoCD sync → live, and back via revert.
