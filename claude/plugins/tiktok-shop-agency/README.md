# TikTok Shop for Agency

Monitor client shops, order status, inventory, and performance on TikTok Shop.

TikTok Shop for Agency connects Claude to TikTok Shop through the official Partner Model Context Protocol (MCP) server. After OAuth authorization in Partner Center, agencies can compare GMV, traffic, and conversion across authorized client shops, inspect catalog inventory and order fulfillment status, and check campaign eligibility with read-only access (`all:read`). Write actions such as modifying products, fulfilling orders, sending notifications, or enrolling client shops in campaigns must be performed directly in Partner Center.

## What You Can Do (Read-Only)

- View TikTok Shops authorized to your Partner / TSP agency account
- Query client store products, inventory levels, orders, and fulfillment status
- Compare client shop GMV, traffic, conversion, operational risks, and campaign eligibility

## Setup & Authentication

1. Install **TikTok Shop for Agency** in Claude.
2. Connect the official **TikTok Shop for Agency** MCP Connector in Claude chat or Cowork (in Claude Code, connect directly via the bundled `.mcp.json` configuration, or contact your workspace admin in a managed organization).
3. Sign in with your TikTok Shop Partner Center account and authorize the requested client shops (`all:read`), then return to the conversation.
4. **Disconnect / Revoke**: You can disconnect the integration in Claude's plugin/connector settings at any time, or revoke the OAuth grant directly in TikTok Shop Partner Center.

- **Remote MCP Endpoint**: `https://open-api.tiktokglobalshop.com/mcp`
- **Partner Center**: https://partner.tiktokshop.com
- **Support**: https://partner.tiktokshop.com/docv2/page/6661ee49ea792702c925ff02
- **Privacy Policy**: https://partner.tiktokshop.com/docv2/page/6678f02fe7617302ddb59351
- **Terms & Conditions**: https://partner.tiktokshop.com/docv2/page/1xd5pa76

## Example Prompts

1. Compare GMV, traffic, conversion, and key risks across my client shops for the last 30 days. Highlight top outliers.
2. Which client shops need attention today? Prioritize top issues and list recommended next steps by shop.
3. Check campaign eligibility across my client shops and show the top opportunities by shop.

MCP server: `tiktok_shop_partner`. Tool results reflect the read-only scope and client shops granted under your current OAuth authorization.

## Security & License

- To report a security vulnerability, please follow [SECURITY.md](../../../SECURITY.md) (do not open a public issue).
- Licensed under the [Apache-2.0 License](LICENSE).
