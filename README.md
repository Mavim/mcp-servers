# Mavim MCP

<img src="icons/mavim-mcp.svg" alt="Mavim MCP" width="96" />

**Mavim MCP is the context layer that grounds enterprise AI in how your organization really works, built on Mavim’s Digital Twin of an Organization (DTO).**

It turns your enterprise operating model into AI-ready context: agents can read and update Mavim’s structured knowledge of processes, roles, systems, data, risks, controls, requirements and strategic objectives (repositories, topics, fields, relationships, charts and reports), and generate context-aware answers from Mavim repository data.

## About this repository

Public metadata for the remote [Model Context Protocol](https://modelcontextprotocol.io) servers hosted by
[Mavim](https://www.mavim.com). The servers run on Mavim Cloud; this repository contains no server code. It holds the
listing information used by MCP registries and catalogs: descriptions, icons and `server.json` registry entries.

| Server | Endpoint | Docs |
|---|---|---|
| <img src="icons/mavim-mcp.svg" width="24" /> **Mavim MCP**<br/>The DTO-based context layer that grounds enterprise AI in how your organization really works. | `https://mcp.mavimcloud.com/context/mcp` | [servers/context](servers/context/README.md) |

Every connection needs two things: a **Microsoft work or school account** (OAuth sign-in) and a **Mavim subscription
key**, passed as `?Ocp-Apim-Subscription-Key=<your-subscription-key>` on the endpoint or as the `Ocp-Apim-Subscription-Key`
header. The key identifies your Mavim product subscription for usage limits; it is not used to sign in. See the
[server documentation](servers/context/README.md#subscription-key) for details.

## Layout

```text
icons/                                  Icons (SVG + 256/512 px PNG) referenced by registries and catalogs
servers/<server>/README.md              What the server does, how to connect, tool list
servers/<server>/server.json            Entry for the official MCP Registry (registry.modelcontextprotocol.io)
.github/workflows/publish-mcp-registry.yml   Publishes a server.json to the MCP Registry (manual run)
```

## Icon URLs

| Format | URL |
|---|---|
| SVG | `https://raw.githubusercontent.com/Mavim/mcp-servers/main/icons/mavim-mcp.svg` |
| PNG 512 | `https://raw.githubusercontent.com/Mavim/mcp-servers/main/icons/mavim-mcp-512.png` |
| PNG 256 | `https://raw.githubusercontent.com/Mavim/mcp-servers/main/icons/mavim-mcp-256.png` |

## Publishing to the MCP Registry

Server names use the `com.mavimcloud/` namespace, which is verified through a DNS TXT record on `mavimcloud.com`
(`v=MCPv1; k=ed25519; p=<public key>`). The matching private key (hex) is stored as the repository secret
`MCP_REGISTRY_PRIVATE_KEY`. To publish, raise `version` in the server's `server.json`, then run the
**Publish to MCP Registry** workflow and choose the server.

## Support

For questions about these MCP servers, contact Mavim support via [mavim.com](https://www.mavim.com).
