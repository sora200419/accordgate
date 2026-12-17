# Brief: AccordGate — Concordium Trusted Agent Compliance Gateway

## Goal
A gateway that lets companies decide which AI agents may call their services: agents carry a Concordium-anchored identity, calls are gated by privacy-preserving checks and priced with x402 micro-payments, and every decision lands in a tamper-evident audit trail (EU AI Act angle). TODO: confirm this framing against the hackathon brief.

## Who uses or judges it
Hackathon judges (Concordium Trusted Agents). In the product story: compliance officers who govern agents, and agent developers who integrate with the gateway.

## Deadline
TODO (not set yet)

## Core user path
<!-- The one path that must work end to end. Each step becomes a slice. TODO: confirm. -->
1. Compliance officer signs in and registers an agent (DID, key, spend limits).
2. Officer sets a gate policy on an endpoint (required predicates, price, caps).
3. The agent calls the endpoint through the gateway; it is allowed, challenged for x402 payment, or blocked.
4. The decision appears in the hash-chained audit ledger; the officer anchors the ledger root on Concordium testnet; the server checks the transaction on testnet (finalized, right sender, right data) and only then links it to CCDScan.
5. Officer revokes the agent (kill switch); the next call is blocked.

## Acceptance criteria
- [ ] The app installs and builds from a clean clone
- [x] Core path steps 1–5 work in the deployed app (2026-11-19, https://accordgate.onrender.com/; details in README "Deploy". x402 settlement and the "ZKP" checks are simulated and labelled)
- [x] Every simulated result is labelled as simulated (S3, 2026-11-18)
- [ ] The demo script in `docs/DEMO.md` runs end to end on the live site, done for real within a day before delivery

## Out of scope (not doing)
- Real zero-knowledge proofs: the jurisdiction and age checks stay self-reported and labelled simulated.
- Real x402 settlement and CIS-3 gas sponsorship: no money moves.
- Writing agents to the CIS-8004 contract: the registry is local.
- State that survives restarts on the live site (Render free, accepted in the deploy slice).
- Mainnet anything.

## Milestones
| Date | Milestone | Done when |
| --- | --- | --- |
| 2026-11-18 (local and CI green) | Demo builds and runs | `npm ci`, `npm run lint`, `npm run build` pass from a clean clone |
| 2026-11-19 (live at https://accordgate.onrender.com/, CI green on PR 6) | Walking skeleton deployed | App reachable at a public Render URL, CI green; state resets on sleep/redeploy (accepted) |
| 2026-11-18 (done; CI green, run 44259897748) | Server API protected | Mutating routes require a signed-in owner (SECURITY S1) |
| TODO | Feature freeze | Only bug fixes and demo prep after this date |
| TODO | Delivery | Everything in the deliverables list below is submitted |

## Deliverables
- [ ] Deployed URL
- [ ] Public repository with README
- [ ] Demo video
- [ ] Pitch / slides
- [ ] Submission form

## Open questions
- Which store is the source of truth: the server JSON file or Firestore?
- Which parts must be real on testnet for judging (anchoring, x402 settlement, credential checks), and which may stay simulated if labelled? Current state: anchoring and its server check, wallet sign-in and Ed25519 verification of agent requests are real (in the sandbox the server signs with the agent's demo key); x402, "ZKP", CIS-8004 and CIS-3 are simulated (table in `docs/DEMO.md`).
- Hosting platform: decided 2026-11-19, Render free web service (`render.yaml`). Open: whether judging needs state to survive restarts (then Render Starter + disk, about $7.25/month).

## Demo / delivery script
<!-- Exact steps to show it working. Run this for real before every delivery. -->
Full script with pre-flight checklist, video storyboard and pitch outline: `docs/DEMO.md` (UI script not yet run end to end). In short:
1. Warm the live URL, sign in with the owner wallet (testnet, enough CCD for one transaction).
2. Register an agent with a VCDC domain; create a gated endpoint with an x402 fee (it gets the EU/EEA allow-list and limits by default).
3. Sandbox: 402, simulated pay and retry gives 200; the jurisdiction/age preset gives 403.
4. Audit ledger: anchor the root on testnet; wait for "verified" and open CCDScan.
5. Revoke the agent; the "revoked" preset gives 403 `BLOCKED_REVOKED`.
