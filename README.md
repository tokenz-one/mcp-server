# Tokenz MCP Server

Connect GitHub Copilot or another MCP client to [Tokenz](https://tokenz.one) to add checkout to your app, build a webshop, and track sales and payouts. Tokenz hosts the server, so there's nothing to install locally.

## Connect with GitHub Copilot in VS Code

1. Open the Command Palette and run **MCP: Add Server**.
2. Choose **HTTP**, enter `https://mcp.tokenz.one/mcp`, and name the server `tokenz`.
3. Start the server and sign in with your Tokenz Merchant Dashboard account. Choose **Test** for a checkout integration or **Live** for sales reports and webshop editing. Review the requested permissions before approving.
4. In Copilot Chat, ask **“Use Tokenz to check my connection. Which mode and permissions do I have?”** The `check_auth` tool reports your connection settings without changing anything.

For manual setup, add the `tokenz` entry to `mcpServers` in [`.mcp.json`](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) at the root of your project.

```json
{
  "mcpServers": {
    "tokenz": {
      "type": "http",
      "url": "https://mcp.tokenz.one/mcp",
      "tools": ["*"]
    }
  }
}
```

Other clients can use the same URL with **Streamable HTTP** and **OAuth**. Leave the authorization header blank so your client can start sign-in.

## Try it

| Task | Ask your agent |
| --- | --- |
| Add checkout | “Read the Tokenz checkout docs and show me where to create a checkout session in this project.” |
| Test a payment | “Create a test checkout for my product and give me the link. After I pay with a test card, check the order status.” |
| Build a webshop | “Use my existing products to draft a storefront. Summarize the draft for review and leave it unpublished.” |
| Review sales | “Compare the last seven days of sales with the previous seven. Which products sold the most?” |
| Reconcile payouts | “List last month's payouts by currency and link to each payout in the dashboard.” |

## Choose permissions

Your dashboard role limits what the agent can do. You can narrow access further when you sign in.

- **Checkout testing** requires permission to create test API keys. Tokenz creates a test key on first use. Checkout and refund tools operate in Test mode only.
- **Sales and payouts** require a Live connection with read access. You can leave all write permissions off for reporting.
- **Webshop editing** requires a Live connection and edit access. Publishing requires a separate permission in addition to editing.

To change permissions, reconnect and review the consent screen. To revoke access, open **Settings → Account → Connected apps** in the Merchant Dashboard.

For documentation and webhook tools without signing in, use `https://docs.mcp.tokenz.one/mcp` instead. See the [Tokenz integration guide](https://docs.tokenz.one/en/v3/checkout/get-started#sign-in-(no-api-key)) for more examples.
