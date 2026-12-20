# Hungary Birds Explorer

A bilingual (Hungarian / English) field guide to 16 common birds of Hungary — names, habitat, diet, size, migration status, traits and real bird calls. Frontend is a React + Vite static site; the data currently ships bundled in the app.

> **Heads up:** the live Azure site is deployed from a *different* repository. See [Where the site is actually hosted](#where-the-site-is-actually-hosted).

## Live site

**<https://delightful-field-04743f803.6.azurestaticapps.net>**

Verified reachable (HTTP 200, title "Birds of Hungary"). No custom domains are configured — the `*.azurestaticapps.net` hostname is the only entry point.

## Azure inventory

All resources live in subscription **`bakai`** (`718548c9-9412-48ac-ad74-347308c0f638`), tenant `05968706-04cf-4fde-89e1-21404761f537`, signed in as `tamas.bakai@gmail.com`.

### Resource group `rg-tamasbakai-3712_ai` (primary)

| Resource name | Type | Location | Notes |
| --- | --- | --- | --- |
| `aswascale2zero-3axtyyubaf7jy` | Static Web App | West Europe | **The live site.** Free SKU. Deployed from `b-tamas/ai-agentic` `main`. |
| `sttamasbakai053001690618` | Storage account (StorageV2) | Sweden Central | `Standard_LRS`. Blob endpoint <https://sttamasbakai053001690618.blob.core.windows.net/>. Public access disabled. |
| `ai-tamasbakai2124ai053001690618` | Azure AI Services (`AIServices`) | Sweden Central | `S0`. Endpoint <https://ai-tamasbakai2124ai053001690618.cognitiveservices.azure.com/>. |
| `kv-tamasbak053001690618` | Key Vault | Sweden Central | <https://kv-tamasbak053001690618.vault.azure.net/> |
| `tamasbakai-2124_ai` | ML workspace (Hub) | Sweden Central | Basic SKU. |
| `tamasbakai-2970` | ML workspace (Project) | Sweden Central | Basic SKU. |
| `aswascale2zerosnyjaos3yoyay` | SQL logical server | Sweden Central | Now hosts only `master`. See [Removed resources](#removed-resources). |

### Resource group `pets_group`

| Resource name | Type | Location |
| --- | --- | --- |
| `apimgateway1` | API Management | West Europe — <https://apimgateway1.azure-api.net> |
| `pets-vnet`, `pets-nsg`, `aadds-vnet`, `aadds-nsg` | Networking | Austria East |
| `pets_key` | SSH public key (`Microsoft.Compute/sshPublicKeys`) | Austria East |
| `tamasbakai-4695-resource`, `tamasbakai-3954-resource` (+ `-logs`, `-appinsights`) | Application Insights / Log Analytics | Sweden Central, West Europe |

### Removed resources

| Resource | Deleted | Why |
| --- | --- | --- |
| `aswascale2zero-db` (SQL DB, `GP_S_Gen5` serverless) | 2026-12-18 | Was costing €4.26/month in pure storage (`General Purpose Data Stored`, 23.09 GB-month) with €0 compute — the DB had been paused since 2026-11-06 and pausing did not reduce the bill. See [Cost history](#cost-history). |

Long-term retention was `PT0S`, so no LTR backups remain billable. Point-in-time-restore backups linger a few days after deletion.

## Where the site is actually hosted

This is the most confusing part of the setup, so it is worth stating plainly:

| | This repository | Deployed repository |
| --- | --- | --- |
| Repo | `b-tamas/Hungary-Birds-Explorer` | `b-tamas/ai-agentic` |
| Framework | React + Vite (`artifacts/hungary-birds`) | SvelteKit + `adapter-static` |
| Deploy target | Replit Autoscale (`.replit`) | Azure Static Web Apps |
| Workflow | none | `.github/workflows/deploy-swa.yml` |

**Azure does not build from this repo.** Pushing here does not update the live site. The Azure Static Web App is wired to `b-tamas/ai-agentic` `main`, and that repo's workflow runs `npm run check`, `npm run build`, then `Azure/static-web-apps-deploy@v1` with `app_location: build`.

Infrastructure for the Azure side is defined in `b-tamas/ai-agentic` → `infra/main.bicep`, with resource names derived as:

```bicep
var normalizedProjectName = toLower(replace(projectName, '-', ''))   // 'aswascale2zero'
var storageAccountName    = take('${normalizedProjectName}${uniqueString(resourceGroup().id)}', 24)
var cosmosAccountName     = take('${normalizedProjectName}${uniqueString(resourceGroup().id, 'cosmos')}', 44)
var staticWebAppName      = take('${normalizedProjectName}-${uniqueString(resourceGroup().id)}', 40)
```

Note: that repo's `docs/ENVIRONMENT-MAP.md` still calls the Static Web App `aswascale2-3axtyyubaf7jy`. The real resource name is **`aswascale2zero-3axtyyubaf7jy`**.

## Cost history

Azure Cost Management, subscription `bakai`, EUR.

| Month | SQL Database | Storage | Total |
| --- | --- | --- | --- |
| 2026-10 | €0.00 | €0.00 | €0.00 |
| 2026-11 | €4.26 | €0.00 | €4.26 |
| 2026-12 (to 18th) | €2.89 | €0.00 | €2.89 |

100% of the SQL spend was the `General Purpose Data Stored` meter at $0.13685/GB-month — **no compute charges**, because the database auto-paused after 15 idle minutes. Two consequences worth remembering:

1. A paused serverless SQL database still bills for storage. Pausing saves compute, not the base cost.
2. `General Purpose Data Stored` bills on the **maximum size the database has reached**, so the figure never falls when rows are deleted.

Everything else in the subscription is effectively free: Static Web Apps Free SKU, and storage at €0.0004/month.

## Planned database: Cosmos DB

The next step is Azure Cosmos DB for NoSQL rather than another SQL database, to support several small sites from one subscription. Constraints confirmed from the current price list (Sweden Central, USD retail) and Microsoft docs:

| Item | Value |
| --- | --- |
| Free tier | 1000 RU/s + 25 GB, **one account per subscription**, lifetime |
| Free tier availability | Provisioned/autoscale only — **not** available on serverless accounts |
| Provisioned RU/s | $0.008/hour per 100 RU/s (≈ $5.84/month per 100 RU/s) |
| Serverless | $0.305 per 1M RUs, no free tier, no minimum |
| Storage (RU meter) | $0.25/GB-month |
| Containers per shared-throughput DB | 25 before the RU/s floor rises |
| Minimum RU/s, shared manual | `MAX(400, 400 + (containers − 25) × 100)` |
| Minimum RU/s, shared autoscale | `1000 + (containers − 25) × 1000` |

Practical reading: **up to 25 containers stay free** on the provisioned free tier. That covers roughly 25 sites (or 25 containers spread over fewer sites). Past that, either consolidate collections into fewer containers with a `siteId` partition key, or move to serverless and pay per request.

`infra/main.bicep` in `b-tamas/ai-agentic` already declares a serverless Cosmos account (`EnableServerless`) plus a `${normalizedProjectName}-db` database — but as of this writing **no Cosmos account exists in the subscription** (`az cosmosdb list` returns `[]`). The Bicep has not been applied.

## Repository layout

pnpm workspace, Node.js 24, TypeScript 5.9.

```
artifacts/
  hungary-birds/     React + Vite frontend (the app)
    src/birds.ts       16 bird records — the data source of truth
    src/bird-media.ts  image/sound attribution per bird
    src/pages/        route components
  api-server/        Express 5 API (health endpoint only so far)
  mockup-sandbox/    scratch UI sandbox
lib/
  db/                Drizzle ORM + pg — schema is empty, no tables yet
  api-spec/          OpenAPI spec (source for codegen)
  api-zod/           Zod schemas generated from the spec
  api-client-react/  Generated React Query hooks
scripts/
```

## Run locally

Requires `pnpm`. `PORT` and `BASE_PATH` are mandatory for the frontend — `vite.config.ts` throws without them.

```bash
pnpm install

# Frontend (port 5000)
PORT=5000 BASE_PATH=/ pnpm --filter @workspace/hungary-birds run dev

# API server
pnpm --filter @workspace/api-server run dev

# Everything else
pnpm run typecheck
pnpm run build
```

`DATABASE_URL` is documented as required in `replit.md`, but no code currently reads it — `lib/db/src/schema/index.ts` exports nothing. The app is fully static.

## Known gaps

- **No API in production.** `/api/health` and `/api/birds` both 404 on the live host; the deployed SvelteKit site is prerendered static. The Express API in `artifacts/api-server` has only a `healthz` route and is not deployed anywhere.
- **Two codebases, one product.** The React app here and the SvelteKit app in `ai-agentic` both implement "Birds of Hungary". Only the SvelteKit one is live. Worth deciding which is canonical.
- **`replit.md` is an unfilled template.** Its "Where things live", "Architecture decisions", "Product" and "Gotchas" sections are still placeholders.
- **Unused Azure services.** The AI Services account, two ML workspaces, Key Vault and the APIM gateway are not referenced by either bird app. They are not billed at meaningful cost today, but they are candidates for cleanup.
- **Cosmos DB documented but undeployed.** Bicep exists; no account exists.

## Checking Azure state

```bash
az account show
az resource list -g rg-tamasbakai-3712_ai -o table
az staticwebapp show -n aswascale2zero-3axtyyubaf7jy -g rg-tamasbakai-3712_ai \
  --query '{name:name,host:defaultHostname,repo:repositoryUrl,branch:branch,sku:sku.name}' -o json
az sql db list --server aswascale2zerosnyjaos3yoyay -g rg-tamasbakai-3712_ai -o table
az cosmosdb list -o table
```

`az costmanagement` does not exist in the CLI, and `az consumption usage list` returns nulls. Query costs with `az rest` against `Microsoft.CostManagement/query`; the endpoint rate-limits aggressively and will return `429 Too Many Requests`, so retry after a pause.

```bash
az rest --method post \
  --url "https://management.azure.com/subscriptions/718548c9-9412-48ac-ad74-347308c0f638/providers/Microsoft.CostManagement/query?api-version=2023-03-01" \
  --body '{"type":"ActualCost","timeframe":"MonthToDate","dataset":{"granularity":"None","aggregation":{"total":{"name":"Cost","function":"Sum"}},"grouping":[{"type":"Dimension","name":"ServiceName"}]}}' \
  --query "properties.rows" -o json
```
