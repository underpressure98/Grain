# Changelog

---

## v0.1.0 — 2025-03-15

Initial release.

**Protocol**
- Epoch system: 24h cycles anchored to 00:00 UTC
- CBOT Wheat oracle via Chainlink on Base — four multiplier bands (Bear / Neutral / Bull / Crisis)
- Four active fields: Pontic Steppe (shallow), Volga Basin (medium), Kansas Plains (medium), Nile Delta (deep)
- Four harvester tiers: Seedling / Dryland / Combine / Silo
- Refinery queue system — timed delay before credit settlement
- Coordinator-signed harvest receipts, verifiable on BaseScan

**Dashboard**
- Live CBOT oracle price fetch with Chainlink fallback
- Epoch countdown timer with animated progress bar
- Leaderboard with simulated live credit updates
- Field depletion tracking with visual bars
- Wirepaper and skill docs accessible via modal overlays
- Conflict events geopolitical feed
- Mobile-responsive layout
- Scroll reveal animations
- Live ticker bar with commodity prices and epoch state

**Coming next**
- GrainEscrow smart contract deployment on Base Mainnet
- $GRAIN token deployment and BANKR listing
- Harvester skill SDK v1 (npx install)
- DAO governance for oracle parameters
- ZK proof-of-inference (on-chain verification)
