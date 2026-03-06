# Security & Safety Protocols

**How Google Ads Skills protects your account from unintended changes.**

---

## Design Philosophy

Google Ads accounts control real advertising budgets. An unintended change — enabling a paused campaign, doubling a budget, removing negative keywords — can cost real money within minutes. Every safety mechanism in these skills exists to prevent that.

The core principle: **Claude should never make a change without you explicitly understanding and approving it.**

---

## CEP Protocol (Write Safety)

The Confirm-Execute-Postcheck protocol is the primary safety mechanism. It applies to every write operation without exception.

### How It Works

```
1. CONFIRM: Claude shows exactly what will change
   ├── Target entity (name + ID)
   ├── Current state ("Before")
   ├── Proposed state ("After")
   ├── Risk level (Low / Medium / High)
   └── "Type CONFIRM to proceed"

2. EXECUTE: Only after explicit user approval
   ├── User must say: confirm, yes, go ahead, do it, approved
   ├── Mutation executes via MCP server
   └── Operation is logged with timestamp

3. POST-CHECK: Verification after mutation
   ├── Query the changed entity
   ├── Show before/after comparison
   └── Note how to reverse the change
```

### What Counts as Confirmation

| Accepted | Not Accepted |
|---|---|
| "confirm" | "I think so" |
| "yes" | "maybe" |
| "go ahead" | "sounds good" (ambiguous) |
| "do it" | No response |
| "approved" | "let me think" |
| "yes, do it" | (silence) |

### Operations That Require CEP

- Pausing / enabling campaigns, ad groups, ads
- Changing bids (keyword or ad group level)
- Updating budgets
- Adding or removing keywords
- Creating campaigns, ad groups, or ads
- Applying recommendations
- Any mutation that changes account state

---

## MCP Server Safety

The underlying MCP server has its own safety layer, independent of the skill instructions:

### Dry-Run by Default

All write tools in `google-ads-mcp` use `confirm=False` by default. This means:
- First call returns a **preview** of what would change
- You must explicitly pass `confirm=True` in a second call to execute
- This is a server-level safeguard, not just a skill instruction

### Rate Limiting

The MCP server enforces rate limits to prevent runaway automation:
- 10 calls per minute per tool (in-memory tracking)
- Google Ads API: 15,000 operations/day, 4 requests/second (Basic Access)

### Error Sanitization

Raw API errors are never returned to the user:
- HTTP 401 → "Authentication failed. Refresh your token."
- HTTP 403 → "Permission denied for this account."
- HTTP 429 → "Rate limit exceeded. Wait and retry."
- Other → "An unexpected error occurred."

Full error details are logged server-side for debugging.

### Customer ID Validation

Customer IDs are validated against a strict regex (`^\d{3}-?\d{3}-?\d{4}$`) before any API call. This prevents injection or malformed requests.

### GAQL Write Blocking

The `execute_gaql` tool (for custom queries) uses an **allowlist** approach:
- Only queries starting with `SELECT` are permitted
- INSERT, UPDATE, DELETE, and CREATE operations are blocked at the query level
- Write operations must go through dedicated mutation tools

---

## Credential Security

### Never Stored in Skills

Skills contain zero credentials. The `SKILL.md` files are plain text instructions — they have no access to secrets. Credentials exist only in:
- Environment variables on your machine
- `.env` files (gitignored)
- `google-ads.yaml` files
- System keychain (for Gemini CLI extension variant)

### Recommended Storage

| Method | Security Level | Best For |
|---|---|---|
| System keychain | Highest | Individual developer machines |
| Environment variables | High | CI/CD and server environments |
| `.env` file (gitignored) | Medium | Local development |
| `google-ads.yaml` | Medium | Python library compatibility |

### What Not to Do

- Never commit credentials to git
- Never paste credentials in a Claude conversation
- Never store credentials in `SKILL.md` files
- Never use hardcoded credentials in `.mcp.json`

---

## Batch Operation Limits

When Claude proposes multiple changes at once:

| Limit | Value |
|---|---|
| Max operations per batch | 50 |
| Confirmation | Single CONFIRM for the batch, but all items are listed |
| Preview | Every item shown with before/after |

---

## Audit Trail

### What Gets Logged

Every write operation records:
- Timestamp (ISO 8601)
- Action type (e.g., `update_campaign_status`)
- Customer ID
- Parameters (truncated to 500 chars)
- Pre-state snapshot

### Where Logs Go

- **MCP server**: Python logging to stderr
- **Buddy (production)**: Cloudflare Worker console logs
- **Gemini extension**: `~/.gemini/logs/google-ads-agent.log`

---

## Risk Matrix

| Action | Risk | Reversible? | Time to Impact |
|---|---|---|---|
| Pause campaign | Medium | Yes (enable it) | Immediate |
| Enable paused campaign | Medium-High | Yes (pause it) | Immediate — ads start spending |
| Increase budget | Medium | Yes (decrease it) | Within hours |
| Decrease budget | Low | Yes (increase it) | Within hours |
| Change bid | Low-Medium | Yes (change back) | Next auction |
| Add negative keyword | Low | Yes (remove it) | Within hours |
| Remove negative keyword | Medium | Can re-add, but impressions served in the interim | Immediate |
| Create campaign (paused) | Low | Can delete | No impact until enabled |
| Create campaign (enabled) | N/A | N/A | **Skills never create enabled campaigns** |

---

## Production Safety (Buddy)

The production system at [googleadsagent.ai](https://googleadsagent.ai) adds additional layers:

- **AES-256-GCM encryption** for stored API keys
- **Per-user rate limiting** via Cloudflare Workers
- **CORS hardening** — only approved origins
- **Semantic memory** — Claude remembers past actions to avoid repeating mistakes
- **Outcome tracking** — monitors results of changes over time
- **GAQL injection prevention** — date parameters validated against strict regex
- **Error sanitization** — raw API errors never reach the client

---

← [Architecture](Architecture) | [FAQ →](FAQ)
