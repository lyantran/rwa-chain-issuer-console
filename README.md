# RWA Chain Issuer Console

Issuance, compliance and analytics console for tokenized real-world assets on RWA Chain testnet (chain ID 77410).

**Live demo:** https://lyantran.github.io/rwa-chain-issuer-console/

## Pitch (one paragraph)

We are building an issuer console that lets a real-world-asset issuer prepare a compliant token issuance on RWA Chain in one flow: register the asset and offering-document hash, configure jurisdiction and investor-allowlist/KYC checks, generate RWA-20/RWA-3643 issuance metadata, deploy through the explorer Deploy flow, and then track NAV, coupons, holders and transfer restrictions in an analytics dashboard — starting with tokenized treasuries and private credit, where sub-cent fees and 2-second blocks make frequent NAV updates and small-denomination access practical.

## What the demo does today

- Read-only live RWA Chain testnet status via `https://sepolia-rpc.rwa-chain.io` (chainId + latest block), no wallet signing and no custody.
- Issuance preparation form (asset type, name, symbol, supply, NAV, jurisdiction) that generates structured issuance metadata JSON.
- Compliance-readiness checklist and score (issuer verification, document hashing, allowlist/KYC, transfer restrictions).
- Analytics preview (allocation) and links to the RWA Chain explorer, faucet and Developer Hub.

## Network

- Network: RWA Chain Testnet
- Chain ID: 77410 (0x12e62)
- RPC: https://sepolia-rpc.rwa-chain.io
- Explorer: https://testnet.rwa-chain.io/explorer
- Standards referenced by the explorer: RWA-20, RWA-721, RWA-3643, RWA-4626

## Roadmap / grant use

1. **M1 — Issuance + compliance core:** issuer onboarding, document-hash registry, allowlist manager, audit log.
2. **M2 — On-chain deployment:** RWA-20/RWA-3643 templates, explorer Deploy integration, testnet pilot with a demo treasury asset.
3. **M3 — Analytics + secondary readiness:** NAV/coupon history, holder concentration, transfer-restriction reporting, secondary-market readiness checks.

Grant funds would cover product engineering, security review of deployment templates, and testnet pilot support. The RWA Chain site states builder grants are up to $50,000 and paid in $RWAINC.

## Disclaimer

Testnet demo only. Not financial advice, not an offer of securities, and no real assets are issued here.
