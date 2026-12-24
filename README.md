# Number Nine MCP Server

Give AI agents (**Claude Desktop, Claude Code, Cursor, Windsurf, Antigravity**) private virtual phone numbers (SMS & Voice OTP with transcription) and disposable temp email inboxes across 50+ countries via **Model Context Protocol (MCP)**.

- **Remote Streamable HTTP Endpoint:** `https://mcp.number9.online/` (`JSON-RPC 2.0`, MCP `2025-03-26`)
- **Official Reference:** [https://number9.online/mcp](https://number9.online/mcp)

## Built-in Safety for Autonomous Agents

1. **Mandatory Spend Caps:** every paid tool requires `max_price_cents` and `idempotency_key`, enforced alongside a daily MCP spending cap.
2. **Prompt-Injection Sanitization:** inbound SMS and email bodies come from untrusted third parties. `wait_for_code` and `get_rental_voicemails` extract and return the sanitized OTP code without dumping adversarial text into your agent's context.

## 12 Available MCP Tools

| Tool | Type | Description |
|---|---|---|
| `list_services` | Read | Live catalog of services, countries, and email domains with pricing & stock |
| `get_balance` | Read | Current balance, API status, and remaining daily MCP spend cap |
| `buy_sms_activation` | Spend Guard | Purchase a one-time phone number for SMS OTP |
| `buy_email_activation` | Spend Guard | Purchase an isolated disposable email inbox |
| `rent_number` | Spend Guard | Long-term dedicated number rental (1–365 days) for SMS & Voice calls |
| `wait_for_code` | Read · Sanitized | Wait for and extract sanitized OTP code from SMS, email, or rental |
| `get_rental_voicemails` | Read · Sanitized | Audio recordings and AI speech-to-text OTP transcripts for rented numbers |
| `list_orders` | Read | List active or historical SMS, Email, and Rental orders |
| `renew_rental` | Spend Guard | Renew an active number rental for 1–365 days |

## Quick Setup

### Cursor / Windsurf / Antigravity (`mcp_config.json`)
```json
{
  "mcpServers": {
    "number9": {
      "url": "https://mcp.number9.online/",
      "headers": {
        "Authorization": "Bearer sk_live_YOUR_KEY"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "number9": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.number9.online/",
        "--header",
        "Authorization: Bearer sk_live_YOUR_KEY"
      ]
    }
  }
}
```

## Links

- Number Nine Platform: https://number9.online/
- MCP Documentation: https://number9.online/mcp
- REST API v2 Docs: https://number9.online/api/doc
