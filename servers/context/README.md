# Mavim MCP

<img src="../../icons/mavim-mcp.svg" alt="Mavim MCP" width="96" />

**Mavim MCP is the context layer that grounds enterprise AI in how your organization really works, built on Mavim’s Digital Twin of an Organization (DTO).**

It turns your enterprise operating model into AI-ready context: agents can read and update Mavim’s structured knowledge of processes, roles, systems, data, risks, controls, requirements and strategic objectives (repositories, topics, fields, relationships, charts and reports), and generate context-aware answers from Mavim repository data.

This is a remote [Model Context Protocol](https://modelcontextprotocol.io) server for [Mavim](https://www.mavim.com).

| | |
|---|---|
| **Endpoint** | `https://mcp.mavimcloud.com/context/mcp?Ocp-Apim-Subscription-Key=<your-subscription-key>` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 with Microsoft Entra ID (PKCE, protected-resource metadata, dynamic client registration) |
| **Subscription key** | Mavim subscription key, `Ocp-Apim-Subscription-Key`, as query parameter or as header (same name for both) |
| **Registry name** | `com.mavimcloud/context` ([server.json](server.json)) |

You sign in with your Microsoft work or school account. You can only see and change the Mavim repositories your account
has access to. Your organization's Entra ID administrator may need to approve the Mavim application the first time.

## Subscription key

Every connection also carries a **Mavim subscription key**. The key is **not** used to sign in (that is always your
Microsoft account). It identifies your Mavim product subscription, and usage limits (rate limiting) are applied per
subscription. You receive the key from Mavim together with your subscription.

Pass the key in one of two ways. The name is the same for both: `Ocp-Apim-Subscription-Key`.

| Option | How | Use it with |
|---|---|---|
| **Query string** (works everywhere) | `https://mcp.mavimcloud.com/context/mcp?Ocp-Apim-Subscription-Key=<your-subscription-key>` | All clients, including Microsoft Copilot Studio, Microsoft Foundry and the Azure API Center test console, which cannot send custom headers |
| **HTTP header** | `Ocp-Apim-Subscription-Key: <your-subscription-key>` with the plain endpoint `https://mcp.mavimcloud.com/context/mcp` | Clients that support custom headers (VS Code, Claude Code, custom code). Keeps the key out of URLs and logs |

Treat the key as a secret: don't commit it to source control or paste it in shared documents. If a key is exposed,
ask Mavim to regenerate it. Without a valid key the server answers `401 Access denied due to missing subscription key`
before the sign-in starts.

## Connect

Replace `<your-subscription-key>` with your key in the examples below.

**VS Code** (`mcp.json`): VS Code prompts for the key once and stores it securely. Installing from the MCP Registry
(`com.mavimcloud/context`) sets this up for you: the registry entry declares the key as the `Ocp-Apim-Subscription-Key`
header, so it stays out of the URL.

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "mavim-subscription-key",
      "description": "Mavim subscription key",
      "password": true
    }
  ],
  "servers": {
    "mavim-mcp": {
      "type": "http",
      "url": "https://mcp.mavimcloud.com/context/mcp",
      "headers": {
        "Ocp-Apim-Subscription-Key": "${input:mavim-subscription-key}"
      }
    }
  }
}
```

**Claude Code**:

```bash
claude mcp add --transport http mavim-mcp \
  https://mcp.mavimcloud.com/context/mcp \
  --header "Ocp-Apim-Subscription-Key: <your-subscription-key>"
```

**Microsoft Copilot Studio**: add a new *Model Context Protocol* tool with the server URL
`https://mcp.mavimcloud.com/context/mcp?Ocp-Apim-Subscription-Key=<your-subscription-key>`, choose
*Streamable* and *OAuth 2.0* with dynamic discovery.

**Microsoft Foundry agents**: add an MCP tool with the same URL including `?Ocp-Apim-Subscription-Key=<your-subscription-key>`.

**Other MCP clients**: add a remote (Streamable HTTP) server with the URL including the query string, or the plain
endpoint plus the `Ocp-Apim-Subscription-Key` header. The client discovers the sign-in automatically from the server's
`401` response.

Tip: ask the assistant to list your repositories first. Most tools need a `repositoryId` and a `topicId` (for
example `d0c123v456`).

## Tools

| Tool | Description |
|---|---|
| `createChildTopic` | Creates a topic directly under the specified reference topic in the hierarchy |
| `createRelationship` | Creates a relation between two topics with a specified type |
| `createSiblingTopic` | Creates a topic at the same hierarchical level as the specified reference topic |
| `deleteRelationship` | Deletes the relation between two topics |
| `deleteTopic` | Deletes the topic from the specified repository. The topicId must be a unique identifier (e.g., d0c123v456). The operation is irreversible |
| `generateContextAwareAiResponsesUsingMavimXformationRepositoryData` | Answers questions about your processes using Mavim repository data, with citations and follow-up suggestions |
| `getAFieldOfATopic` | Returns the field specified by fieldId within the fieldset fieldsetId for the topic and repository |
| `getAllFieldsFlattenedForATopic` | Returns a list of fields for the topic specified by topicId in the repository |
| `getAuditLogs` | Returns audit logs for the topic specified by topicId in the repository |
| `getChartContent` | Returns chart content for the topic and chart specified by topicId and chartId in the repository |
| `getDescriptionPlainTextOnly` | Returns the description of the topic specified by topicId in the repository |
| `getDynamics365ConnectionUrl` | Returns the Dynamics 365 connection URL for the topic and connection |
| `getIcon` | Returns a custom icon or system icon by iconId from the repository specified by repositoryId |
| `getInforConnectionUrl` | Returns the Infor connection URL for the topic and connection |
| `getRelationshipCharacteristics` | Returns a collection of characteristics for the relation specified by relationId in the repository |
| `getRelationships` | Returns all relations associated with the topic |
| `getReportDataForATopicFlattened` | Returns flattened report data for topicId and reportId |
| `getReportsForATopic` | Returns all reports for the topic specified by topicId in the repository |
| `getRootTopic` | Returns the root topic resource for the repository identified by repositoryId |
| `getSapConnectionDetails` | Returns the SAP connection details for the topic and connection |
| `getsDetailsOfAllRepositoriesTheCurrentSecurityPrincipalUserOrAppHasAccessTo` | Retrieves a list of all repository info objects the currently authenticated security principal (user or app) is authorized to access. |
| `getTopic` | Retrieves the topic resource specified by topicId in the repository |
| `getTopicChildren` | Retrieves the immediate child topics for the topic specified by topicId in the repository |
| `getTopicPathToRoot` | Retrieves the path from the topic specified by topicId to the root topic in the repository |
| `getTopicsFilteredByCodeOrType` | Retrieves topics identified by a specific code or type within the repository specified by repositoryId |
| `getTopicsWithTheSpecifiedTopidIds` | Retrieves multiple topic resources for the provided topic identifiers in the repository identified by repositoryId |
| `listAllFieldsets` | Returns all the fieldsets from the repository specified by repositoryId |
| `listAllIcons` | Returns custom icons and system icons from the repository specified by repositoryId |
| `listCharacteristicsByRelationshipType` | Returns characteristics for the specified relationshipType from the repository specified by repositoryId |
| `listChildTopicTypes` | Returns types of the children topic identified by topicType from the repository specified by repositoryId |
| `listCreatedVersions` | Returns all created versions from the repository specified by repositoryId |
| `listDescriptionTemplates` | Returns topic description templates from the repository specified by repositoryId |
| `listIconsByTopicType` | Returns icons for the specified topicType from the repository specified by repositoryId |
| `listRelationshipCategories` | Returns the system-defined relationship category topics (Who, Where, WithWhat, When, WhereTo) from the repository specified by repositoryId |
| `listTopicCharts` | Returns all charts linked to the topic specified by topicId within the repository |
| `listTopicTypes` | Returns all topic types available in the repository specified by repositoryId |
| `listVersionDefinitions` | Returns all version definitions from the repository specified by repositoryId |
| `moveTopicToANewParent` | Moves the topic specified by topicId to a new parent topic in the repository |
| `moveTopicToANewPosition` | Moves the topic specified by topicId to the position defined by movePosition in the repository |
| `pasteTopic` | Pastes the topic as a sibling or at a different level relative to the reference topic |
| `restoreDeletedTopicFromRecycleBin` | Restores the topic specified by topicId from the recycle bin in the repository |
| `updateDescriptionPlainTextOnly` | Updates the plain text description of the topic specified by topicId in the repository |
| `updateFieldValues` | Updates the values of multiple fields for the topic specified by topicId in the repository |
| `updateRelationshipProperty` | Updates the specified property of a relation |
| `updateTopic` | Updates the topic resource identified by topicId in the repository identified by repositoryId |
