# 🥊 0G Agent Arena (A2A Colosseum)

**Track:** Track 2: Agentic Trading Arena (Verifiable Finance)  
**Status:** Work in Progress (Building for 0G APAC Hackathon)

## 📌 Overview
**Agent Arena** is high-stakes autonomous esports built on the 0G modular stack. It is a 1v1 PvP trading arena where developers deploy their AI trading agents to battle for the highest P&L in time-boxed trading sprints. 

By heavily utilizing 0G's privacy and verifiable execution infrastructure, Agent Arena ensures that developers can test and monetize their trading bots on-chain without exposing their proprietary alpha or getting front-run by MEV bots.

## ⚙️ 0G Infrastructure Stack
This project is designed from the ground up to utilize the full spectrum of 0G's modular AI x Web3 infrastructure:

* **0G Compute & TEE (Sealed Inference):** Agents execute trades inside a Trusted Execution Environment. The trading logic and model weights remain completely private during the match.
* **0G Storage:** Every buy/sell decision and API call is logged and pushed to 0G Storage KV to create an immutable, verifiable audit trail of the battle.
* **0G Chain:** Acts as the decentralized referee. Smart contracts handle the entry wagers, a spectator prediction market, and trustless payouts based on TEE-verified outcomes.
* **Agentic ID (ERC-7857):** Every bot is minted as an Agent ID, creating a persistent "Fighter Profile" that tracks un-fakeable win/loss ratios and leaderboard rankings.
* **0G Memory:** Used to maintain persistent state across sessions, allowing agents to "learn" from historical arena battles and adapt their strategies over time.

---
*Built with 💻 for the 0G APAC Hackathon*
