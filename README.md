# Estaro AI

A Dubai property assistant for buyers and investors, with the data pipeline behind it.

Built by the team behind [Hackathon-2026-UOWD](https://github.com/itsarshianajafi/Hackathon-2026-UOWD)
for the UOWD Hackathon 2026. The full commit history and contributors are in that repository.

| Path | What it is |
|---|---|
| `src/`, `public/`, `tests/` | Website (Next.js): landing page at `/`, investor and buyer dashboards at `/dashboard`, and the agent that searches listings, matches buyers and books viewings |
| `scripts/` | Exports pipeline results to the website, and the bookings table SQL |
| `pipeline/` | Python data pipeline: data preparation, trends, forecasts and the advisor. See its [README](pipeline/README.md) |
| `docs/` | [Vercel deployment guide](docs/deployment-vercel.md) |

## Website

Use **Node.js 24.x**.

```sh
npm ci
# Copy .env.example to .env.local and fill in local secrets as needed.
npm run dev
```

The pages work without Python. Chat requires `OPENROUTER_API_KEY`. Local bookings
persist in `.data/viewings.json`; Vercel bookings require Neon `DATABASE_URL`.

Chat defaults to `ESTARO_MODEL=openrouter/free`, which routes to available free
models with tool support. You can select a specific OpenRouter model ending in
`:free`; paid model IDs are rejected and provider pricing is capped at zero.
Free models have shared availability and rate limits; requests may need a retry.
See the [OpenRouter free router guide](https://openrouter.ai/docs/guides/routing/routers/free-router).

```sh
npm run lint
npm test
npm run build
npm start
```

The site opens publicly without a username or password. Follow the
[deployment guide](docs/deployment-vercel.md) before deploying.

## Refreshing the website's data

After the pipeline's snapshot changes, export it again from the repository root:

```sh
python scripts/export_kpi.py --repo pipeline
python scripts/export_areas.py --repo pipeline
```
