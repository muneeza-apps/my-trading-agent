## 🚀 Quick Start

### Prerequisites
- Node.js 20+
- Sepolia Test ETH
- Infura/Alchemy RPC URL
- Kraken Pro Account

### Installation

```bash
git clone https://github.com/muneeza-apps/my-trading-agent.git
cd my-trading-agent
npm install
cp .env.example .env
```

### Setup .env File

```env
SEPOLIA_RPC_URL=your_rpc_url
PRIVATE_KEY=your_wallet_private_key
KRAKEN_API_KEY=your_kraken_key
KRAKEN_API_SECRET=your_kraken_secret
TRADING_PAIR=XBTUSD
INTERVAL_SECONDS=30
```

### Deploy & Run

```bash
# Deploy smart contracts
npx hardhat run scripts/deploy.ts --network sepolia

# Register agent
npm run register

# Run agent (Terminal 1)
npm run run-agent

# Launch dashboard (Terminal 2)
npm run dashboard
```

Visit **http://localhost:3000** to see live trading 📊

---

## 🎯 Key Features

✅ Smart Contract Integration  
✅ Real-Time Trading  
✅ Transparency & Auditability  
✅ Live Monitoring Dashboard  

---

## 🔐 Security

- Uses testnet only (no real funds)
- Private keys never committed
- Smart contract-based validations
- Cryptographic signatures on all decisions

---

## 🛠️ Available Commands

```bash
npm run build           # Build TypeScript
npm run deploy          # Deploy contracts to Sepolia
npm run register        # Register agent on-chain
npm run run-agent       # Start the trading agent
npm run dashboard       # Launch web dashboard
```

---

## 🎓 About This Project

This project was developed for **MIT's Global Level Hackathon** combining blockchain technology, AI, and smart contracts.

---

## 📄 License

MIT License

---

## 📞 Questions?

- Check GitHub Issues for troubleshooting
- Review code comments for explanations
- Test in paper trading mode first

---

**Happy Trading! 🚀**
