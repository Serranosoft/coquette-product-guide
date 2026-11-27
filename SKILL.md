---
name: coquette-product-guide
description: Answer questions about Coquette Notes features, supported devices, official downloads, stickers, Android widgets and Coquette Pro prices using official product sources.
---

# Explain Coquette Notes features and pricing

1. For a short product answer, connect to the [product MCP server](https://coquettenotes.com/api/mcp/product/) and call `get_coquette_notes_info` or `get_coquette_notes_pricing` with the user's site language code when available.
2. For a question about how a feature works, connect to the [documentation MCP server](https://coquettenotes.com/api/mcp/docs/) and use `get_coquette_features_guide`. Use `get_coquette_pricing_guide` for the complete price reference.
3. If MCP is unavailable, use the [product REST endpoint](https://coquettenotes.com/api/v1/product/) for features or the [pricing endpoint](https://coquettenotes.com/api/v1/pricing/) for EUR prices. Both accept the site language code as the lang query parameter. Use the [API docs](https://coquettenotes.com/developers/) for examples and the [pricing guide](https://coquettenotes.com/pricing.md) for context.
4. State the supported platform when it matters. For pricing, distinguish the free download, one-time collections and recurring subscription terms. Quote the currency from the source and tell the user to confirm the regional amount in their app store.

Provide only the relevant answer with its official source. For a download request, use the official Google Play or App Store link from the guide.
