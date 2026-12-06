# Coliving MCP Server

Find furnished private and shared rooms in coliving communities for stays of a month or longer, directly from AI assistants including ChatGPT, Claude, Codex, GitHub Copilot in VS Code, and other compatible MCP clients.

## What you can do

- Search published accommodation by destination, dates, budget, room type and amenities.
- Compare monthly prices, room and property amenities, community features and resident reviews.
- Check room calendars and dated prices, and open direct listing links on Coliving.com.
- Ask questions about coliving and booking policies.
- With authorization, prepare and submit approved booking requests, follow their progress, or manage your own host listings.

Public discovery and help tools are anonymous and read-only. No Coliving account or API key is required.

## Connect your AI assistant

| Assistant | Connection |
|---|---|
| ChatGPT | [Plugin installation](https://mcp.coliving.com/guides/chatgpt) |
| Claude | [Remote connector](https://mcp.coliving.com/guides/claude) |
| Codex | [Plugin or CLI](https://mcp.coliving.com/guides/codex) |
| GitHub Copilot / VS Code | [One-click or manual setup](https://mcp.coliving.com/guides/vscode) |
| Gemini CLI, OpenCode and other MCP clients | [Client configuration examples](CLIENTS.md) |

All connections use the same hosted endpoint. Client compatibility does not imply directory approval or verified support for every OAuth operation.

For automated discovery, see [llms.txt](llms.txt), [agent guidance](AGENTS.md) and the [registry manifest](server.json).

## Install in GitHub Copilot / VS Code

[Open the official VS Code installation guide](https://mcp.coliving.com/guides/vscode) and use its one-click installation link, or configure the server manually:

1. Open a project folder in VS Code, sign in to GitHub Copilot, and select **Copilot** as the session target in Chat.
2. Run **Chat: Open Customizations** from the Command Palette, open **MCP Servers**, and add an **HTTP** server.
3. Enter `https://mcp.coliving.com/mcp` and name the server `coliving`.
4. Choose **Global → Copilot Global** for your personal Copilot configuration when offered, or an appropriate workspace configuration.
5. Review the server details and trust prompt, then enable Coliving in the Copilot session.

For standard VS Code MCP JSON configuration:

```json
{
  "servers": {
    "coliving": {
      "type": "http",
      "url": "https://mcp.coliving.com/mcp"
    }
  }
}
```

For client-specific setup and organization policies, see [VS Code MCP servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers). The hosted service uses Streamable HTTP; no local runtime or package is required.

## Try these prompts

- Find furnished private rooms in Lisbon for a two-month stay, with a budget of €1,500 per month. Include direct listing links and availability evidence for my entire stay.
- Compare three Barcelona coliving spaces with coworking, Wi-Fi and private bathrooms. Include dated prices and mark unknown amenities.
- Check the room calendar and estimated total cost for my selected dates.
- Summarize resident reviews, including recurring advantages and concerns.
- Explain how booking requests work, with links to the relevant help articles.
- Prepare a booking request for my selected room and dates. Show me the current price and terms before submitting anything.
- Show the status of my existing booking.

## Tools

### Anonymous discovery and help

| Tool | Purpose |
|---|---|
| `search_locations` | Resolve destinations |
| `search_listings` | Search published monthly accommodation |
| `get_listing` | Retrieve property and room details |
| `get_filter_options` | Discover supported filters |
| `compare_listings` | Compare listings |
| `recommend_listings` | Rank options against preferences |
| `check_availability` | Inspect room calendar evidence |
| `search_amenities` | Explore room and property features |
| `search_reviews` | Retrieve resident feedback |
| `get_host` | Retrieve published trust information |
| `search_helpcenter` | Search public help articles |
| `get_help_article` | Read a published help article |
| `search`, `fetch` | Find and retrieve citation-ready public help articles |

### Authorized tools

| Tool | Additional scope | Purpose |
|---|---|---|
| `get_booking`, `list_bookings`, `get_booking_journey` | `bookings:read` | Read personal booking details and next steps |
| `prepare_booking_request` | `bookings:write` | Review current room, price, terms and missing details; does not submit |
| `create_booking_request` | `bookings:write` | Submit an explicitly approved request; does not take payment |
| `list_my_listings`, `get_listing_publish_status`, `get_listing_action_plan` | `listings:read` | Read managed host listings |
| `update_listing_basics` | `listings:write` | Update a listing owned by the authorized host |

Protected tools require OAuth with `mcp:use` and the relevant additional scope. Role and ownership checks apply. Tool availability depends on client support and granted permissions.

## Authentication, booking and payment

Public searches require no credentials. Account-specific actions use Coliving OAuth when a protected tool requests authorization. Read-only grants do not automatically permit writes. Booking write clients must authorize the exact resource `https://mcp.coliving.com/mcp`.

Review the exact room, dates, price, terms, application questions and any profile changes before explicitly approving submission. Preparing a request does not reserve a room. Submission may send booking notifications and update explicitly approved profile fields, but a pending request is not a confirmed stay and no payment is taken by these tools. Complete payment separately through the secure checkout link returned for the booking when applicable.

Starting prices and calendar information can change; distinguish estimated costs and calendar evidence from a confirmed booking. Never share passwords, card details or access tokens in chat or public configuration.

## Connection details and support

| Setting | Value |
|---|---|
| Publisher | Coliving.com |
| Registry name | `com.coliving/coliving` |
| Endpoint | https://mcp.coliving.com/mcp |
| Transport | Streamable HTTP |
| Public authentication | None |
| Protected authentication | OAuth |

- [MCP documentation](https://mcp.coliving.com/docs)
- [VS Code installation guide](https://mcp.coliving.com/guides/vscode)
- [Tool reference](https://mcp.coliving.com/tools)
- [Examples](https://mcp.coliving.com/examples)
- [Server health](https://mcp.coliving.com/health)
- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.coliving%2Fcoliving&version=latest)
- [Coliving.com](https://coliving.com)

If Coliving does not appear in Copilot, check the session target, MCP configuration and organization policy. For security concerns, contact security@coliving.com.

## About this repository

This is the official public documentation and discovery repository for the hosted Coliving MCP service. It does not contain server implementation, internal infrastructure or credentials.

Copyright © 2026 Coliving.com. All rights reserved.
