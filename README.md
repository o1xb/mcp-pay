 
**MCP-Pay** is a payment middleware that enables MCP builders to monetize their services.


### How It Works

When an agent like **Cursor** or **Claude** calls an MCP tool with a Paywall Service, the MCP responds with a payment requirement. The agent then:

1. Uses the **Wallet MCP** to generate a **signed transaction**.
2. Repeats the request to the MCP, now including the signed payload.
3. The MCP verifies the payment by contacting the **Facilitator**, which:
   - Validates the transaction on-chain
   - Confirms receipt of funds
4. If valid, the MCP proceeds to fulfill the original request.

This enables **autonomous, API-level payments** between agents and service providers.

## ✨ Getting Started

### 1. Clone the Repo

```bash
git clone https://github.com/o1xb/mcp-pay.git
cd mcp-pay
```

### 2. Run the Facilitator

```bash
cd server
npm install
```

Add your env:

```env
SOLANA_PRIVATE_KEY=your_base58_encoded_private_key
```

Then start the server:

```bash
npx nitro dev
```

---

## 🤖 MCP Configuration (Claude)

Update your Claude `claude.desktop.json` config to register the two MCPs:

```json
{
  "mcpServers": {
    "buy_stuff_server": {
      "command": "/Users/yourname/workspace/buy_stuff_mcp/.venv/bin/python",
      "args": [
        "/Users/yourname/workspace/buy_stuff_mcp/server.py"
      ]
    },
    "wallet_mcp": {
      "command": "/Users/yourname/workspace/wallet_mcp/.venv/bin/python",
      "args": [
        "/Users/yourname/workspace/wallet_mcp/server.py"
      ]
    }
  }
}
```

---

## 🍚 Try It Out

Once both MCPs are running, open Claude and ask:

> *"Buy me some oranges."*

The agent will:

1. Discover the product
2. Request a signed payment payload from the wallet
3. Submit the signed payload to the facilitator
4. Complete the purchase ✅

![Claude Find](/claude_find.png)

![Claude Buy](/claude_buy.png)
