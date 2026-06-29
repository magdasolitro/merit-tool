# Merit Tool

Interactive web application for guided regulatory assessment (React + Vite). State is managed in the browser via Redux; no backend is required for local use.

## Prerequisites

- **Node.js 24** (matches the Docker builder image)
- **npm** (comes with Node)

For the Docker workflow below, you also need **Docker** and **Docker Compose**.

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

The image is a multi-stage build: Node builds static assets into `dist/`, then nginx serves them with SPA fallback for client-side routing.

To build and run the image without Compose:

```bash
docker build -t xreg:latest .
docker run --rm -p 3000:3000 xreg:latest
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

## Deploy to production

The app is a static SPA. After `npm run build`, deploy the contents of `dist/` to any static host, or run the Docker image on your infrastructure.

### Static hosting

1. Run `npm ci --legacy-peer-deps && npm run build`.
2. Upload `dist/` to your host (S3 + CloudFront, Netlify, GitHub Pages, etc.).
3. Configure the host to serve `index.html` for unknown paths (SPA fallback), as nginx does in the Dockerfile.

A `vercel.json` is included for deployments on [Vercel](https://vercel.com/) with client-side routing rewrites.
