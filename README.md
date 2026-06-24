# Merit Tool

Interactive web application for guided regulatory assessment (React + Vite). State is managed in the browser via Redux; no backend is required for local use.

## Prerequisites

- **Node.js 24** (matches the Docker builder image)
- **npm** (comes with Node)

For Docker or GCP deployment, you also need Docker. See [`terraform/README.md`](terraform/README.md) for GCP deploy prerequisites.

---

## Launch locally (development)

From the repository root:

```bash
npm ci --legacy-peer-deps
npm run dev
```

Open **http://localhost:3000** in your browser.

The Vite dev server runs on port **3000** with hot reload. Use `--legacy-peer-deps` because some dependencies (notably Arwes) have peer dependency conflicts.

### App routes

| Path | Page |
|---|---|
| `/` | Intro |
| `/home` | Start |
| `/app` | Phase 1 |
| `/app/phase2` | Phase 2 |
| `/app/phase3` | Phase 3 |
| `/app/result-phase` | Results |

---

## Launch with Docker (production build)

Build and run the nginx-served production image locally:

```bash
docker compose up --build
```

Open **http://localhost:3000**.

To stop the container:

```bash
docker compose down
```

---

## Other npm scripts

| Command | Description |
|---|---|
| `npm run build` | Build static assets into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm test` | Run Jest tests |
| `npm run lint` | Run ESLint |

---

## Deploy to GCP

For VM deployment behind Caddy (HTTPS), configure `.env` and `terraform/terraform.tfvars`, then run:

```bash
bash terraform/setup.sh
```

Required `.env` variables:

| Variable | Description |
|---|---|
| `SSH_USER` | SSH username on the VM |
| `SSH_KEY` | Path to your SSH private key (the `.pub` key is used by Terraform) |
| `XREG_PROJECT_ROOT` | Path to this repository (must contain the `Dockerfile`) |

Optional: `APP_IMAGE`, `APP_INTERNAL_PORT`, `APP_DEPLOY_DIR`, `TARBALL`.

Full details: [`terraform/README.md`](terraform/README.md).
