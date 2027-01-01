# SolRadar — Solana Mainnet Priority Fee Radar & Read-Only Wallet Inspector

A lightweight, zero-backend, bilingual (**Vietnamese / English**) web tool that queries **Solana Mainnet-Beta JSON-RPC** directly from the browser — with zero private keys required.

Built for **Superteam Vietnam — Build Station: Winter Challenge**.

## Key Features
- **Live Mainnet Telemetry:** Tracks real-time Solana slot height, rolling 60-second TPS, and base network fee (`0.000005 SOL`).
- **Priority Fee Tiers (Eco / Fast / Turbo):** Computes true **P25 / P50 / P90 percentiles** over non-zero recent priority fee slots (`200,000` Compute Units) with a live Canvas 2D trend chart.
- **Multi-RPC 429 Failover:** Automatically switches between public Solana mainnet RPC endpoints (`api.mainnet-beta.solana.com` → `solana-rpc.publicnode.com`) when rate-limited (`HTTP 429`).
- **100% Read-Only Wallet Inspector:** Paste any Solana public address to check live SOL balance, maximum transfer capacity, and recent confirmed/failed transaction signatures — no wallet connect or private key needed.
- **Batch Gas Simulator:** Estimates exact SOL and USD gas costs for single or batch transfers across Eco/Fast/Turbo tiers.

## Tech Stack
- HTML5, Modern CSS3, Vanilla JavaScript (ES6+)
- Solana Mainnet JSON-RPC (`getSlot`, `getRecentPrioritizationFees`, `getRecentPerformanceSamples`, `getBalance`, `getSignaturesForAddress`)
- HTML5 Canvas 2D API

## Quick Start
Open `index.html` directly in any modern browser — no build step or server required.
