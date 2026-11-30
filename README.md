<div align="center">

# Jeremic Arose 

### Backend · Payments Infrastructure · Developer Tooling Engineer

**I build infrastructure that makes money move, fail loudly, and explain itself.**

Kenya · Remote-friendly  
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Rust](https://img.shields.io/badge/Rust-DEA584?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Solidity](https://img.shields.io/badge/Solidity-AA6746?logo=solidity&logoColor=white)](https://soliditylang.org/)

</div>

---

> **Reviewing me for a role?** Read [FiberOps](https://github.com/Jeremicarose/FiberOps) first, then [its architecture](https://github.com/Jeremicarose/FiberOps/blob/main/docs/architecture.md). That is the clearest example of how I design, document, and ship systems.

## Engineering snapshot

| Signal | Proof |
|---|---|
| **Systems design** | One diagnostics engine in FiberOps exposed as UI, HTTP API, CLI, and embeddable library. |
| **Protocol engineering** | CKB-VM Rust type script, Python/TypeScript adapters, shared conformance vectors, signed testnet evidence. |
| **Payments** | Fiber invoices, payment preimages, spend limits, agent-to-agent transfers, cross-chain conditional payouts. |
| **Product delivery** | Live demos, testnet deployments, dashboards, docs, and reproducible local labs. |
| **Curation** | Tutorial and school repos are intentionally hidden. What remains is a deliberate engineering portfolio. |

> **Builder track record:** 7 months in the CKB Builders program, with the contract extended by 4 months following the Registry V2 / MLAT aircraft work.

## Selected work

| Project | What it is | What it proves |
|---|---|---|
| [FiberOps](https://github.com/Jeremicarose/FiberOps) | Explainable payment diagnostics for Fiber on CKB | I can turn low-level RPC state into a usable product with API contracts, evidence tiers, tests, and operator workflows. |
| [AIRCRAFT-MALT](https://github.com/Jeremicarose/AIRCRAFT-MALT) | CKB Registry V2: verifiable identity and lifecycle records | I can write Rust/CKB-VM contracts and maintain cross-language conformance with real testnet evidence. This work led to my CKBuilders contract being extended by 4 months. |
| [FiberAgentPay](https://github.com/Jeremicarose/FiberAgentPay) | Bounded autonomous payments for AI agents | I can design payment systems with safety limits, auditability, real transactions, and a clear demo story. |
| [MLAT_FIBER](https://github.com/Jeremicarose/MLAT_FIBER) | Pay-to-unlock encrypted data using Fiber | I can turn a protocol primitive into a user-visible product flow. |
| [Chama](https://github.com/Jeremicarose/Chama) | Rotating savings circles on Flow | I can ship consumer Web3 UX that hides blockchain complexity. [Live demo](https://chama-eosin.vercel.app). |
| [Agent-Vault](https://github.com/Jeremicarose/Agent-Vault) | Agent execution fabric on Hedera | I can combine Solidity, MCP tooling, session keys, and full-stack dashboards. [Live demo](https://agent-vault-web-jeremicaroses-projects.vercel.app). |

## Systems map

```mermaid
flowchart LR
  N[Fiber nodes / RPC] --> D[FiberOps diagnostics]
  D --> S[UI · API · CLI · SDK]
  I[Invoice preimage] --> U[Pay-to-unlock data]
  A[AI agents] --> P[Bounded CKB payments]
  S --> R[CKB Fiber money rails]
  U --> R
  P --> R
```

## How I work

- **Evidence before adjectives.** If it cannot be run, linked, or verified, I do not present it as finished.
- **One engine, many interfaces.** Build the core right, then expose it through CLI, API, UI, and SDK.
- **Docs are part of the API.** Architecture, contracts, failure modes, and runbooks ship with the code.
- **Safety by default.** Spend limits, explicit evidence tiers, and fail-closed behavior over silent magic.
- **Curation is signal.** I keep the public record focused on work I am happy to defend in an interview.

## Stack

**Languages:** TypeScript · Rust · Python · Solidity · JavaScript · SQL  
**Systems:** CKB/Fiber · CKB-VM · Flow/Cadence · Hedera EVM · NEAR · ERC-4337 · Bitcoin/Lightning *(next target)*  
**Delivery:** Node.js · Next.js · React · Docker · Playwright · Hardhat · GitHub Actions

## Now / next

- **Now:** continuing CKB Builders work and hardening FiberOps into a reusable SDK and hosted operator console.
- **Next:** porting the payment-diagnostics model to Bitcoin/Lightning with BDK/LDK.
- **Open to:** backend, payments infrastructure, developer tooling, protocol, and full-stack Web3 engineering roles.

## Read the engineering docs

- [FiberOps architecture](https://github.com/Jeremicarose/FiberOps/blob/main/docs/architecture.md)
- [FiberOps API contracts](https://github.com/Jeremicarose/FiberOps/blob/main/docs/contracts.md)
- [FiberOps failure modes](https://github.com/Jeremicarose/FiberOps/blob/main/docs/failure-modes.md)
- [Registry V2 project status](https://github.com/Jeremicarose/AIRCRAFT-MALT/blob/main/docs/PROJECT_STATUS.md)

## Contact

**Email:** [arosejeremic5@gmail.com](mailto:arosejeremic5@gmail.com)

GitHub: [@Jeremicarose](https://github.com/Jeremicarose)
