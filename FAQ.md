# FAQ

**Common questions and troubleshooting.**

---

## Installation

### Q: Which plugin bundle should I install?

| You want... | Install |
|---|---|
| Full account management (read + write + math) | `google-ads-full` |
| Analysis only, no risk of accidental changes | `google-ads-readonly` |
| Just set up the API connection | `google-ads-mcp-only` |

### Q: Can I install individual skills instead of bundles?

Yes. You can upload individual `SKILL.md` files to Claude.ai or reference specific skill folders in your Claude Code configuration. Bundles are a convenience feature.

### Q: Does this work with Claude.ai (the web app)?

Yes. Upload the `SKILL.md` files from the `skills/` folder into your project settings. However, MCP server connections are only available in Claude Code and Claude Desktop — Claude.ai can use the math skill and strategy advice without the API.

### Q: Does this work with Claude Desktop?

Yes. Configure the MCP server in `claude_desktop_config.json` (see [Getting Started](Getting-Started)) and Claude Desktop will have live API access.

### Q: Can I use this with Cursor, Windsurf, or other editors?

Any tool that supports Claude Code plugins or MCP servers can use these skills. The MCP server is a standard stdio-based MCP server that works with any compatible client.

---

## Credentials & API

### Q: Where do I get a Google Ads Developer Token?

1. Log in to [ads.google.com](https://ads.google.com)
2. Go to **Tools & Settings** → **API Center**
3. If you don't see API Center, you may need to create a Google Cloud project first
4. Apply for access — Test accounts are free but limited; Basic Access requires approval

### Q: What's the difference between Test and Basic Access?

| Feature | Test Account | Basic Access |
|---|---|---|
| API calls/day | 15,000 | 15,000 |
| Write operations | Limited | Full |
| Data access | Test data only | Live production data |
| Cost | Free | Free |
| Approval | Automatic | Requires application |

### Q: My refresh token expired. How do I get a new one?

1. Go to [OAuth Playground](https://developers.google.com/oauthplayground/)
2. Configure with your Client ID and Client Secret
3. Authorize the Google Ads API scope: `https://www.googleapis.com/auth/adwords`
4. Exchange the authorization code for a refresh token
5. Update your `.env` or `google-ads.yaml` file

### Q: Can I use a service account instead of OAuth?

The Google Ads API supports service accounts, but they require domain-wide delegation. For most users, OAuth with a refresh token is simpler.

### Q: Do my credentials ever leave my machine?

No. Credentials are stored locally (env vars, `.env` file, or YAML) and only sent directly to the Google Ads API by the MCP server running on your machine. The skills themselves contain no credentials and have no access to them.

---

## Features

### Q: Can Claude make changes to my Google Ads account?

Yes, if you install the `google-ads-full` bundle (which includes `google-ads-write`). Every change requires explicit confirmation through the [CEP protocol](Security). If you want read-only access, install `google-ads-readonly`.

### Q: What if I accidentally confirm a change?

Most changes are reversible:
- Paused a campaign? Enable it.
- Changed a budget? Change it back.
- Added a negative keyword? Remove it.

Claude always notes how to reverse a change after executing it.

### Q: Does the math skill need API access?

No. `google-ads-math` works entirely with numbers you provide. It's useful even without a Google Ads account.

### Q: Can Claude manage multiple accounts?

Yes. If your credentials have MCC (Manager Account) access, Claude can list all sub-accounts and operate on any of them. Use `list_accessible_customers` to see all available accounts.

### Q: Does this work with Performance Max campaigns?

Yes. The MCP server includes a `get_pmax_performance` tool specifically for PMax campaigns and asset group data.

### Q: Can Claude create entire campaigns from scratch?

Yes, through the write skill. Claude will walk you through:
1. Campaign settings (name, type, budget, bidding)
2. Ad group creation
3. Keyword targeting
4. Ad copy creation

Each step requires separate confirmation. New campaigns are always created in PAUSED state.

---

## Troubleshooting

### Q: Claude says "Tool execution denied by policy"

This usually means the MCP server isn't configured correctly. Check:
1. Is the MCP server installed? (`pip list | grep ads-mcp`)
2. Is `.mcp.json` in your project root?
3. Are environment variables set?
4. Restart Claude Code after configuration changes

### Q: Claude says "UNAUTHENTICATED"

Your refresh token has expired. Generate a new one via OAuth Playground and update your credentials.

### Q: Claude says "PERMISSION_DENIED"

The customer ID you're targeting isn't accessible with your credentials. Check:
1. Is the `LOGIN_CUSTOMER_ID` set to your MCC ID?
2. Is the target account linked to your MCC?
3. Does your user have the right access level in the Google Ads UI?

### Q: Claude says "DEVELOPER_TOKEN_NOT_APPROVED"

You're using a test account developer token on a production account. Apply for Basic Access at ads.google.com → Tools & Settings → API Center.

### Q: The MCP server seems slow to start

Python cold start can take 2-5 seconds. This is normal for the first request. Subsequent requests are faster. Ensure you're using Python 3.10+ for best performance.

### Q: Claude isn't using the skills — just giving generic answers

Check that the plugin is installed:
```
/plugin list
```

If it shows `google-ads-skills`, the skills are loaded. Try being more specific in your prompts — mention "Google Ads", "campaigns", "ROAS", etc. to trigger skill activation.

### Q: Can I see the raw GAQL queries Claude is using?

Ask Claude to "show me the GAQL query you're using" and it will display the query before executing it. The analysis skill includes all standard GAQL patterns.

---

## Billing & Costs

### Q: Does this cost anything?

- **Skills**: Free (Apache 2.0)
- **MCP server**: Free (open source)
- **Google Ads API**: Free (no per-call charges)
- **Claude usage**: Standard Claude pricing applies
- **Google Ads spend**: Any changes you CONFIRM through write operations affect your real ad budget

### Q: Will Claude spend my ad budget?

Only if you explicitly CONFIRM write operations that increase budgets or enable campaigns. The `google-ads-readonly` bundle cannot make any changes.

---

← [Security](Security) | [Ecosystem →](Ecosystem)
