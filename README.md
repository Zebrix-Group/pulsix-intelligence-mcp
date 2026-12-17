<img src="./pulsix-intelligence.png" alt="Pulsix Intelligence" width="72">

# Pulsix Intelligence MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zebrix-group-pulsix-intelligence-mcp-77d5ce69/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zebrix-group-pulsix-intelligence-mcp-77d5ce69)

Research a US property, market or potential site from an AI assistant. Check public records for ownership, sales, assessments and permits, or investigate exposure to hail and flooding. Check the source, date and missing fields in each result. Coverage varies by jurisdiction and is strongest in Texas.

## Connect

Add `https://mcp.pulsixai.io/mcp` as a **Streamable HTTP** server in an MCP client. No local package is required. You can also use the [ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b14908e060481919b33f9f314a654e4).

Free tools and previews work without signing in. Full results may cost credits. Check the price with `quote` and get approval before spending. If you use an API key, store it in your client's secret manager and send it as a Bearer token in the Authorization header. Keep keys out of prompts and repositories.

## Questions to try

| Question | Where to start |
| --- | --- |
| What building is at 901 Bagby St in Houston, Texas? | Use `property_snapshot` and confirm the address match. |
| Which years of permit records are available for this county? | Use `coverage_check` before interpreting gaps. |
| Which sales or hail records cover this address? | Use `find_workflow` to choose a workflow, then `run_workflow` for the preview. |
| Where did that record come from? | Use `source_provenance` and cite the source date. |

The default connection exposes 11 core tools. Use [the tool catalog](tools.json) to explore all 102 tools, or connect to `https://mcp.pulsixai.io/mcp?toolsets=all` if the client supports a large catalog. Check tool annotations before executing actions such as sending feedback. A missing field means the value is unknown.

## Links

[Setup guide](https://pulsixintelligence.ai/docs/mcp) · [Pricing](https://pulsixintelligence.ai/pricing) · [Sources](https://pulsixintelligence.ai/legal/data-sources) · [Privacy](https://pulsixintelligence.ai/legal/privacy) · [Support](https://pulsixintelligence.ai/contact)

[Official registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.pulsixai%2Fintelligence/versions/latest) · [Glama](https://glama.ai/mcp/connectors/io.pulsixai/intelligence) · [Server manifest](server.json)

Zebrix Group Inc operates the hosted service. This repository contains public connection instructions, branding and catalog metadata. The service implementation is proprietary.
