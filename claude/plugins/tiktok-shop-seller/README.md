# TikTok Shop for Seller

Monitor products, orders, fulfillment status, and performance on TikTok Shop.

TikTok Shop for Seller connects Claude to TikTok Shop through the official Model Context Protocol (MCP) server. After OAuth authorization in Seller Center, sellers can review authorized shop GMV, traffic, and conversion trends, inspect product catalogs and SKU inventory, check order and fulfillment status, and evaluate campaign eligibility with read-only access (`all:read`). Write actions such as changing prices, updating stock, fulfilling orders, or enrolling in campaigns must be performed directly in Seller Center.

## What You Can Do (Read-Only)

- List and inspect your authorized TikTok Shop stores and regions
- Query product catalogs, SKU inventory levels, and listing status
- Inspect order details, shipping status, and fulfillment progress
- Review shop GMV, traffic, conversion, and campaign eligibility

## Setup & Authentication

1. Install **TikTok Shop for Seller** in Claude.
2. Connect the official **TikTok Shop for Seller** MCP Connector in Claude chat or Cowork (in Claude Code, connect directly via the bundled `.mcp.json` configuration, or contact your workspace admin in a managed organization).
3. Sign in with your TikTok Shop Seller Center account and select the shops to authorize (`all:read`), then return to the conversation.
4. **Disconnect / Revoke**: You can disconnect the integration in Claude's plugin/connector settings at any time, or revoke the OAuth grant directly in TikTok Shop Seller Center.

- **Remote MCP Endpoint**: `https://open-api.tiktokglobalshop.com/mcp-merchant`
- **Seller Center**: https://seller.tiktokglobalshop.com
- **Support**: https://seller-us.tiktok.com/university/course?content_id=1113059151578894&learning_id=7433881557567287
- **Privacy Policy**: https://seller-us.tiktok.com/university/essay?knowledge_id=1590706729862967
- **Terms & Conditions**: https://seller-us.tiktok.com/university/essay?knowledge_id=3443508088129300

## Example Prompts

1. Review my shop's last 30 days of GMV, traffic, conversion, and top products. What changed most and what should I do next?
2. Patrol my shop for low stock, weak conversion, campaign gaps, and policy risks. Give me a priority action list for this week.
3. Which campaigns and promotions is my shop eligible for, and which products fit best?

MCP server: `tiktok_shop_merchant`. Tool results reflect the read-only scope and shops granted under your current OAuth authorization.

## Security & License

- To report a security vulnerability, please follow [SECURITY.md](../../../SECURITY.md) (do not open a public issue).
- Licensed under the [Apache-2.0 License](LICENSE).
