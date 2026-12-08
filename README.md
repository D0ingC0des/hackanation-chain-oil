# ChainOil: Recycle Oil. Get Paid. On-Chain.

**Version:** v1.40 · **Live demo:** https://hackanation-chain-oil.vercel.app

> **Demo status:** the frontend is live on Vercel. The hackathon's Supabase backend (the `chainoil` schema) has been decommissioned. The UI and the wallet login work, but collections, the rate API (`/api/oil-rate`), PIX payouts and the oracle sync will fail until a backend is redeployed using the steps under [Local setup](#local-setup).

> Built for the **Hackanation** hackathon (Solana + Chainlink). ChainOil is a mobile-first PWA that pays people instantly over PIX for used cooking oil, mints an on-chain token for every liter collected, and keeps a public, verifiable record of the environmental impact.

---

## The problem

Brazil generates more than **1.5 billion liters** of used cooking oil a year, and most of it goes down the drain. It contaminates rivers, clogs sewers and wastes a resource that could become biodiesel, soap or animal feed. Households have no reason to store it and take it somewhere. Small collectors have no trusted way to prove how much they collected, so they can't sell that impact to companies that need ESG evidence.

## The solution

ChainOil links three parties:

| Party | Who | What they do |
|-------|-----|--------------|
| Citizens | Households, restaurants, bakeries | Hand used oil to a partner operator and get paid by PIX on the spot. No app, no wallet, just a phone number or PIX key. |
| Operators | Registered local collectors | Log each collection in the PWA, sign it with their Phantom wallet and receive **COT** tokens: 1 COT per liter. |
| The chain | Solana devnet + Chainlink | Records each collection, the oil price oracle and every token burn, so anyone can audit the numbers. |

Every collection triggers:

1. **Reward calculation** from the current oil rate (default **R$ 1.20/L**). The rate is published on-chain by a Chainlink CRE workflow.
2. **Two-party signature on Solana.** The operator signs in Phantom, the treasury co-signs on the server, and the transaction is submitted atomically. Neither side can record a collection alone.
3. **COT mint** of 1 COT per liter to the operator. COT is a Token-2022 token with 0 decimals.
4. **PIX payout** to the citizen through Woovi, confirmed by a signed webhook.
5. **Impact log** per liter: 1,000 L of water protected and 1.5 kg of CO₂ avoided.

Operators can later **redeem (burn) COT**, which takes the oil out of the system and records the burn both on-chain and in the database.

> **Operator option:** the operator can pay the citizen out of pocket and keep the COT as an ESG asset.

---

## User flow

```
Login (Phantom wallet)
  └─▶ Onboarding (operator profile: name, PIX key + type)
        └─▶ Collect (citizen phone/PIX key, liters, optional photo)
              └─▶ Processing
                    ├── [1] prepare-collection  → builds tx, operator signs in Phantom
                    ├── [2] process-collection  → treasury co-signs, submits to Solana
                    ├── [3] COT minted to operator token account
                    └── [4] request-payout       → PIX OUT via Woovi
                          └─▶ Success  →  Dashboard (liters, PIX paid, COT, impact)

Redeem (resgate) → prepare-burn → operator signs → process-burn → oil_burns log
```

App routes: `/` (login), `/onboarding`, `/collect`, `/processing`, `/success`, `/dashboard`, `/profile`, `/resgate` (redeem COT), `/ajuda` (wallet setup guide), `/admin` (PIN-protected rate settings), `/reset`.

---

## Architecture

```
            ┌────────────── PWA (React 19 + TanStack Router) ──────────────┐
            │  Phantom wallet · collect · redeem · dashboard · admin       │
            └───────────────┬──────────────────────────────┬───────────────┘
                            │ signed tx                    │ GET /api/oil-rate
                            ▼                              ▼
   Supabase Edge Functions (Deno)                 Vercel Edge Function
   prepare-collection / process-collection        api/oil-rate.ts  ─── reads oil_config
   prepare-burn / process-burn                           ▲
   request-payout-chainoil ──▶ Woovi PIX OUT             │ polled by
   woovi-webhook-chainoil ◀── Woovi (HMAC)        Chainlink CRE workflow
            │                                            │ update_price
            ▼                                            ▼
   Postgres schema `chainoil` (RLS)            Solana program `chain_oil` (Anchor)
   collections · oil_burns · oracle_updates    register_collection · burn · oracle
   workflow_logs · wallet_profiles             COT mint (Token-2022)
```

### Oracle (Chainlink CRE)

- The `chain_oil` program stores the oil price in an `OilOracleState` PDA (seed `["oil_oracle"]`), created once by `initialize_oracle`.
- Only the oracle authority, which is the CRE workflow's wallet, can call `update_price`. Each update carries a `source_timestamp` that must be newer than the last one, so old prices cannot be replayed.
- The workflow reads `GET /api/oil-rate`, compares the result with the on-chain value, calls `update_price` when the price has changed, and logs the run to `chainoil.oracle_updates` and `chainoil.workflow_logs`.
- For the hackathon the workflow runs as a local simulation (`scripts/cre-workflow-simulation.ts`). In production it would be compiled to WASM and deployed to a Chainlink DON.

### On-chain program (Anchor)

- **Program ID (devnet):** `DdyUTHY4Kv1ig4tUUecSKWjsiX4MCXduUuveKJfUpQhh`
- **COT mint (devnet):** `4fPShVRxVyF2T7CY7hwzpDeMhKFP3M5GrPpXSRiAi8KJ`
- Instructions:
  - `register_collection`: stores liters, reward and the Supabase record ID for cross-reference.
  - `burn`: the operator is the only signer and burns COT from their Token-2022 account.
  - `initialize_oracle` and `update_price`: the oil price oracle described above.
- **Token accounts:** the Associated Token Account program is missing on the devnet/testnet release we used (Solana v4.0.0-rc.0). Each operator therefore gets a deterministic Token-2022 account created with `createAccountWithSeed`, using the treasury as the seed base. Only the treasury has to sign.
- CI: `.github/workflows/anchor-ci.yml`.

### PIX payouts (Woovi)

- `request-payout-chainoil` starts a PIX OUT (`/api/v1/payment`) only after the collection is confirmed on-chain. The collection ID is the `correlationId`, and the function is idempotent, so a collection that is already paid or in progress is never paid twice.
- `woovi-webhook-chainoil` checks the HMAC signature and is idempotent. It updates `pix_status` on the collection.

---

## Tech stack

| Area | Choice |
|------|--------|
| Frontend | React 19, TypeScript, TanStack Router (file-based), Tailwind v4, shadcn/ui, PWA |
| Auth | Solana Wallet Adapter with Phantom (non-custodial) |
| Backend | Supabase Postgres with RLS (`chainoil` schema), Storage (collection photos), Edge Functions (Deno) |
| Public API | Vercel Edge Function `api/oil-rate.ts` |
| Blockchain | Solana devnet, Anchor 0.31.1 (Rust), SPL Token-2022 |
| Oracle | Chainlink Runtime Environment (CRE) workflow |
| Payments | Woovi PIX OUT + webhook |
| Hosting | Vercel (SPA + edge API). A Cloudflare Pages config (`wrangler.jsonc`) is also included. |
| Tests | Vitest (`src/__tests__`), Deno tests for edge functions (`supabase/functions/_tests`: CORS, HMAC, webhook logic, input validation) |

---

## Repository layout

```
├── src/
│   ├── routes/            # login, onboarding, collect, processing, success,
│   │                      # dashboard, profile, resgate, ajuda, admin, reset
│   ├── components/        # pages/ (feature UI) + ui/ (shadcn, do not edit)
│   ├── services/          # anchor, collection, burn, rates, profile
│   ├── hooks/ lib/ utils/ constants/ types/
│   └── __tests__/         # unit tests (services, formatters, impact)
├── api/oil-rate.ts        # public rate endpoint read by the CRE workflow
├── supabase/
│   ├── migrations/        # 001–009: schema, profiles, oil_config, collections,
│   │                      # PIX fields, operator signature, oracle/burns/logs
│   └── functions/         # prepare-/process-collection, prepare-/process-burn,
│                          # request-payout-chainoil, woovi-webhook-chainoil, _shared, _tests
├── anchor/programs/chain-oil/src/
│   ├── lib.rs · state.rs · errors.rs
│   └── instructions/      # register_collection.rs · burn.rs · oracle.rs
└── scripts/               # cre-workflow-simulation, initialize-oracle,
                           # smoke-register-collection, seed-demo-user, test-supabase
```

---

## Database (schema `chainoil`)

| Table | Purpose |
|-------|---------|
| `wallet_profiles` | Operator profile tied to the wallet (name, PIX key and type) |
| `oil_config` | Runtime settings, e.g. `rate_per_liter` (BRL) |
| `collections` | Each collection: liters, reward, citizen PIX data, operator signature, Solana tx hash, `pix_status` |
| `oil_burns` | COT redemptions (oil leaving the system) |
| `oracle_updates` | History of every CRE → on-chain price sync |
| `workflow_logs` | Execution log of the CRE workflow |

Clients reach the `chainoil` schema only through edge functions, never directly with the anon key.

---

## Local setup

**Prerequisites:** Node.js 22+, a Supabase project, the Phantom browser extension. For contract work you also need Rust, the Solana CLI and Anchor 0.31.1.

```bash
npm install
```

Create `.env.local`:

```env
VITE_SUPABASE_URL=https://<your-project>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon-key>
VITE_ADMIN_PIN=<admin-pin>
```

Apply `supabase/migrations/001…009` in order in the Supabase SQL editor. The `0001…0006` files belong to an earlier shared schema. Then:

```bash
npm run dev                                         # app
npm test                                            # unit tests
node --env-file=.env.local scripts/test-supabase.mjs   # check DB connection
npx tsx scripts/initialize-oracle.ts                # once, after program deploy
npx tsx scripts/cre-workflow-simulation.ts          # run the oracle sync
```

### Edge function secrets

| Key | Description |
|-----|-------------|
| `WOOVI_APP_ID` | Woovi AppID (base64 of `clientId:clientSecret`) for PIX OUT |
| `TREASURY_KEYPAIR` | Devnet treasury keypair (JSON array) that co-signs collections |

### Smart contract

```bash
cd anchor
anchor build
anchor deploy --provider.cluster devnet
anchor test
```

---

## Impact model

| Metric | Per liter |
|--------|-----------|
| Water protected | 1,000 L |
| CO₂ avoided | 1.5 kg |
| PIX paid | Oracle rate (default R$ 1.20) |
| COT minted | 1 |

---

## Status and roadmap

- [x] Mobile-first PWA with Phantom login, onboarding, collect, dashboard, redeem and admin
- [x] Supabase schema (001–009) with RLS and edge functions
- [x] Anchor program deployed to devnet: `register_collection`, `burn`, `initialize_oracle`, `update_price`
- [x] Operator + treasury co-signed collections on devnet
- [x] COT Token-2022 mint on devnet
- [x] Woovi PIX OUT + idempotent webhook (sandbox)
- [x] Chainlink CRE oracle workflow (local simulation)
- [ ] Deploy the CRE workflow to a Chainlink DON
- [ ] Production Woovi account with an enforced webhook secret (sandbox skips HMAC for now)
- [ ] Mainnet deployment and real collection partners

---

## Team

Built by **William R. V. Nunes** ([@D0ingC0des](https://github.com/D0ingC0des)) with the DevFellowship community, using AI coding agents (Claude Code) under human review.

## License

MIT. See [LICENSE](./LICENSE).
