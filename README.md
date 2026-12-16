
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

## MCP Tools

The [Lena connector in Claude](https://claude.com/marketplace/connectors/extuitive) lists 36 MCP tools for managing Meta advertising workflows, creative assets, performance analytics, and brand research.

Sign in to Lena to use these tools. Access to advertising accounts depends on your Meta account permissions.

| Category | Available Tools |
|---|---|
| Organizations and ad accounts | `list_organizations`, `list_organization_members`, `set_default_organization`, `list_ad_accounts` |
| Meta account settings and actions | `get_meta_ad_config`, `get_meta_ad_identities`, `get_meta_actions` |
| Campaigns and ads | `list_meta_objects`, `create_meta_campaign`, `create_meta_adset`, `create_meta_adcreatives`, `create_meta_ads`, `update_meta_object` |
| Audiences and targeting | `list_meta_audiences`, `get_meta_audience`, `create_meta_custom_audience`, `search_meta_targeting`, `estimate_meta_reach` |
| Performance reporting | `get_meta_insights` |
| Creative search and analysis | `search_creative`, `describe_creative`, `group_aspect_ratio_variants` |
| File uploads | `create_upload_batch`, `sign_upload_parts`, `complete_upload`, `list_upload_batches`, `list_upload_content`, `get_upload_content`, `send_uploads_to_meta` |
| Upload links | `create_upload_share_link`, `get_upload_share_link`, `send_upload_share_link_email`, `revoke_upload_share_link` |
| Brand research | `start_brand_research`, `get_brand_research` |
| Support | `contact_support` |

The complete MCP tool schemas and input parameters can be inspected through an authenticated connection.

## Prompt Templates

The [Claude directory](https://claude.ai/directory/extuitive) lists four reusable Lena prompt templates.

| Prompt | Description |
|---|---|
| `build_meta_campaign` | Prepare a Meta advertising campaign. |
| `bulk_upload_creative` | Upload multiple images or videos in one batch. |
| `collect_creative_via_link` | Collect files from a client or creative team through an upload link. |
| `research_brand` | Start research on a brand. |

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
- [Lena Connector in Claude](https://claude.com/marketplace/connectors/extuitive)

## Support

For installation instructions, connection guidance, and troubleshooting, visit [Lena Support](https://www.letlena.com/support).
