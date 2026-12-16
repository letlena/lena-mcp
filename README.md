# Lena MCP Server

Lena is an AI marketing assistant that brings Meta advertising workflows into MCP-compatible AI assistants, including Claude, ChatGPT, and Codex.

**Website:** [https://www.letlena.com](https://www.letlena.com/)

**Documentation:** [Lena Support](https://www.letlena.com/support)

## Key Features

- Meta Ads campaign and ad set creation.
- Bulk creative uploads and ad preparation.
- Advertising performance analysis, including ROAS, CPA, CTR, and spend.
- Creative organization and performance comparison.
- Pre-launch advertising checks.
- Customer and brand research.
- Human approval before ads go live.

## Available Capabilities

| Capability | Description |
|---|---|
| Campaign management | Prepare campaigns and ad sets for Meta. |
| Creative management | Upload, organize, and evaluate advertising assets. |
| Performance analytics | Review advertising metrics and identify trends. |
| Creative insights | Compare creative characteristics against results. |
| Brand research | Investigate customer feedback and purchasing objections. |
| Quality assurance | Identify potential advertising errors before launch. |

## Example Prompts

- Prepare ads from my latest creative batch and keep them paused.
- Compare campaign performance over the past two weeks.
- Identify common characteristics of my highest-performing creatives.
- Review my campaign settings before launch.
- Research customer objections to my product.
- Compare acquisition costs across my active ad sets.

## Supported AI Assistants

- Claude
- Claude Code
- ChatGPT
- Codex

## MCP Server Configuration

| Property | Value |
|---|---|
| Server name | Lena |
| Server type | Remote |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Endpoint | https://www.letlena.com/mcp |

## Installation

### Claude

1. Open Claude and navigate to Customize > Connectors.
2. Search for Lena and select Connect.
3. Sign in to your Lena account and authorize the connection.
4. Start a new conversation.
5. Connect your Meta account when required.

### Codex

Add the remote MCP server:

```bash
codex mcp add lena --url https://www.letlena.com/mcp
```

Authenticate:

```bash
codex mcp login lena
```

Restart Codex and verify the connection:

```bash
codex mcp list
```

### ChatGPT

Lena lists ChatGPT among its supported AI assistants. For setup guidance, refer to the instructions provided by Lena:

https://www.letlena.com/setup.md

MCP connectivity depends on the features available in your ChatGPT account.

## Documented Workflows

Lena documents the following workflows for Claude:

- `bulk_upload_creative`
- `collect_creative_via_link`
- `build_meta_campaign`

The complete MCP tool inventory can be inspected through an authenticated connection.

## Authentication and Security

Lena uses OAuth authentication. Access to Meta advertising accounts requires the appropriate account permissions.

New ads are created in a paused state for review before activation.

## Resources

- [Lena Website](https://www.letlena.com/)
- [Setup Guide](https://www.letlena.com/support)
- [MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.letlena%2Flena)

## Support

For setup assistance, visit [Lena Support](https://www.letlena.com/support) or contact support@letlena.com.

## About This Repository

This repository contains configuration and documentation for connecting to the Lena remote MCP server. The server itself is hosted by Lena.
