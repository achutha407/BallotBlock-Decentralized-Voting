# BallotBlock – Decentralized Voting

**BallotBlock** is a full-stack decentralized voting dApp that enables users to vote on proposals using blockchain-based tokens. Voting is transparent, secure, and tamper-proof. Only token holders can participate, mimicking a simple DAO governance system.

## Features
- Wallet integration with **MetaMask**.
- ERC-20 token-based voting system (each token = 1 vote).
- Cast votes for proposals stored on-chain.
- Real-time display of vote counts.
- Full-stack implementation with **React frontend + Solidity backend + Node.js server (optional)**.

## Tech Stack
- **Frontend:** CSS/HTML  
- **Backend:** Node.js 
- **Blockchain:** Ethereum Testnet or Polygon Testnet  
- **Smart Contracts:** Solidity (ERC-20 for voting tokens + Ballot contract)  
- **Wallet Integration:** MetaMask  

## Architecture
1. **Frontend React App:** Connect wallet, display proposals, cast votes, view results.
2. **Token Management:** ERC-20 token represents voting power, distributed to participants.
3. **Voting Smart Contract:** Stores votes in a mapping and ensures only eligible wallets vote.
4. **Results Display:** Fetch vote counts and display in frontend in real-time.


