# Non-Custodial ETH to BTC Cross-Chain Swap Tool

Swap Ethereum (ETH) directly for native Bitcoin (BTC) without wrapped WBTC bridges or centralized custody.

- **Live Swap Terminal:** [https://swapveil.com](https://swapveil.com)
- **Private Send Relay:** [https://swapveil.com/private-send](https://swapveil.com/private-send)
- **SEO Guides & Technical Docs:** [https://swapveil.com/blog](https://swapveil.com/blog)
- **Order Tracker:** [https://swapveil.com/txs](https://swapveil.com/txs)
- **Category:** `use_case` | **Region:** Global (English)

## Technical Specifications

| Parameter | Details |
| :--- | :--- |
| **Output Asset** | Native L1 Bitcoin (not WBTC or cbBTC) |
| **Bridge Risk** | No smart-contract lock-and-mint exposure |
| **Wallet Support** | MetaMask, Rabby, Ledger, Trezor |
| **Confirmations** | 6 ETH blocks before BTC dispatch |
| **Primary Quote Pair** | `ETH` -> `BTC` |
| **API Base URL** | `https://swapveil.com/api` |

---

## Quick Start (cURL)

### 1. Fetch Live Market Rates
```bash
curl -s "https://swapveil.com/api/rates" | jq .
```

### 2. Create a Non-Custodial Swap Order (`ETH` -> `BTC`)
```bash
curl -s -X POST "https://swapveil.com/api/swaps" \
  -H "Content-Type: application/json" \
  -d '{
    "sendCoinId": "eth",
    "getCoinId": "btc",
    "sendAmount": 0.4,
    "destAddress": "YOUR_BTC_RECEIVING_ADDRESS"
  }'
```

### 3. Sample JSON Response
```json
{
  "order": {
    "id": "SV-7K9M-2P4X",
    "sendCoinId": "eth",
    "getCoinId": "btc",
    "sendAmount": 0.4,
    "expectedGetAmount": 1.428571,
    "depositAddress": "allocated-watch-only-deposit-address",
    "status": "awaiting_deposit",
    "confirmations": 0,
    "requiredConfirmations": 2,
    "expiresAt": "2026-12-22T20:45:00.000Z"
  }
}
```

### 4. Poll On-Chain Confirmation Status
```bash
curl -s "https://swapveil.com/api/swaps/SV-7K9M-2P4X"
```

---

## Node.js Integration (`index.js`)

```bash
node index.js
```

```javascript
import { getRates, createSwap, getSwapStatus } from "./index.js";

const rates = await getRates();
console.log("Live ETH USD price:", rates.prices["eth"]);

// Replace destAddress with your own BTC wallet before executing
// const order = await createSwap({
//   sendCoinId: "eth",
//   getCoinId: "btc",
//   sendAmount: 0.4,
//   destAddress: "YOUR_BTC_ADDRESS"
// });
```

## Python Integration (`client.py`)

```bash
python3 client.py
```

```python
from client import SwapVeilClient

client = SwapVeilClient("https://swapveil.com")
rates = client.get_rates()
print("Rates source:", rates.get("source"))
```

---

## Links & Resources

- **Swap Crypto Instantly (No KYC):** [https://swapveil.com/?from=eth&to=btc](https://swapveil.com/?from=eth&to=btc)
- **Buy Crypto Desk:** [https://swapveil.com/buy-crypto](https://swapveil.com/buy-crypto)
- **GitHub Organization:** [https://github.com/swapveil](https://github.com/swapveil)

## License

MIT License — see [LICENSE](./LICENSE).
