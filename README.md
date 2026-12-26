# pathosai

pathosai — Enterprise Sovereign AIOS Node in Constellation-25 & FacePrintPay (Cygel Sampson White / #MrGGTP). Exposes 6 verified DB capabilities and 45 tracked modules with RPA + NLP build automation.

## 5-Stage RPA + NLP Build Flow
1. Instruction Input & Schema Boot (`./entrypoint_chain.sh`)
2. NLP Analysis & Biometric Auth (FacePrintPay)
3. Portal & Canvas Generation (`index.html`, `canvas.html`, `sponsorship.html`)
4. Build & Packaging (`Dockerfile`, `SHA256SUMS`)
5. Deployment & Total Recall (`c25-total-recall-manifest.json`)

## Verified Capabilities (`master_index.db`)
| Domain | Method | Endpoint | Source |
|---|---|---|---|
| `infra_devops` | `GET` | `/health` | `virtual-platform/backend/server.js` |
| `identity_auth` | `GET` | `/protected` | `virtual-platform/backend/middleware/auth.js` |
| `identity_auth` | `POST` | `/register` | `virtual-platform/backend/routes/auth.js` |
| `identity_auth` | `POST` | `/login` | `virtual-platform/backend/routes/auth.js` |
| `general_platform` | `POST` | `/execute` | `virtual-platform/backend/routes/pathos.js` |
| `general_platform` | `GET` | `/modules` | `virtual-platform/backend/routes/pathos.js` |
