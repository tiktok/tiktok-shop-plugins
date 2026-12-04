# TikTok Shop Plugins

Official declarative plugin packages published by TikTok Shop for AI assistant ecosystems.

## Repository Structure

Plugins are organized by target platform directory so additional platforms and role-specific plugins can be added without breaking existing directory paths:

```text
tiktok-shop-plugins/
├── LICENSE
├── README.md
├── SECURITY.md
└── claude/
    └── plugins/
        ├── tiktok-shop-agency/
        └── tiktok-shop-seller/
```

## Included Plugins

### Claude (Anthropic)

| Plugin | Subdirectory | Remote MCP Server | Scope | Version |
| --- | --- | --- | --- | --- |
| TikTok Shop for Agency | `./claude/plugins/tiktok-shop-agency` | `https://open-api.tiktokglobalshop.com/mcp` | `all:read` (Read-Only) | v1.0.0 |
| TikTok Shop for Seller | `./claude/plugins/tiktok-shop-seller` | `https://open-api.tiktokglobalshop.com/mcp-merchant` | `all:read` (Read-Only) | v1.0.0 |

## Authentication, Privacy & Support

Each plugin connects over HTTPS to TikTok Shop's official remote Model Context Protocol (MCP) server and uses OAuth 2.1 user authorization (`all:read`). No credentials, secrets, or shop data are bundled in this repository.

Please refer to each plugin's `README.md` for setup instructions and role-specific official policies:

- **TikTok Shop for Agency**: [Privacy Policy](https://partner.tiktokshop.com/docv2/page/6678f02fe7617302ddb59351) · [Terms & Conditions](https://partner.tiktokshop.com/docv2/page/1xd5pa76) · [Support](https://partner.tiktokshop.com/docv2/page/6661ee49ea792702c925ff02)
- **TikTok Shop for Seller**: [Privacy Policy](https://seller-us.tiktok.com/university/essay?knowledge_id=1590706729862967) · [Terms & Conditions](https://seller-us.tiktok.com/university/essay?knowledge_id=3443508088129300) · [Support](https://seller-us.tiktok.com/university/course?content_id=1113059151578894&learning_id=7433881557567287)

## Contributions & Issue Reporting

This repository is maintained as an official distribution source for TikTok Shop plugin manifests and documentation, and does not accept external pull requests. For integration or product questions, please reach out through the official support portals above.

## Security

If you discover a potential security issue in this project, or think you may have discovered a security issue, please notify the TikTok Security team via [HackerOne](https://hackerone.com/tiktok) or [security@tiktok.com](mailto:security@tiktok.com).

Please do **not** create a public GitHub issue. See [SECURITY.md](SECURITY.md) for full details.

## License

This project is licensed under the [Apache-2.0 License](LICENSE).
