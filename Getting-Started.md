# Getting Started

This guide walks you through installing Google Ads Skills and connecting them to a live Google Ads account.

---

## Step 1: Install the Skills

### Option A: Claude Code (Recommended)

```bash
# Add the marketplace
/plugin marketplace add itallstartedwithaidea/google-ads-skills

# Install all skills
/plugin install google-ads-full@google-ads-skills

# Or just read-only skills (no write access)
/plugin install google-ads-readonly@google-ads-skills

# Or just the MCP server config
/plugin install google-ads-mcp-only@google-ads-skills
```

### Option B: Claude.ai

1. Go to **Project Settings** in any Claude.ai project
2. Upload the `SKILL.md` files from the `skills/` folder
3. Each skill is self-contained — upload whichever ones you need

### Option C: Claude API

Follow the [Skills API Quickstart](https://docs.claude.com/en/api/skills-guide#creating-a-skill) to attach skills programmatically via the API.

### Option D: Manual (Any Claude Client)

Clone the repo and point your Claude client to the skill folders:

```bash
git clone https://github.com/itallstartedwithaidea/google-ads-skills.git
```

Each `skills/<name>/SKILL.md` file is a standalone skill that can be loaded into any Claude-compatible tool.

---

## Step 2: Connect the Google Ads API (Optional)

The **google-ads-math** skill works without any API connection — it just does PPC calculations. For the other skills, you need live API access via the MCP server.

### Prerequisites

| Credential | Where to Get It |
|---|---|
| **Developer Token** | [ads.google.com](https://ads.google.com) → Tools & Settings → API Center |
| **OAuth Client ID** | [console.cloud.google.com](https://console.cloud.google.com) → APIs & Services → Credentials |
| **OAuth Client Secret** | Same as Client ID |
| **Refresh Token** | OAuth Playground or the `google-ads` Python auth helper |
| **Login Customer ID** | Your MCC account ID (visible at the top of the Google Ads UI, format: `123-456-7890`) |

> **Note:** You need a Google Ads developer token with at least **Basic Access** to use the API. Test accounts have limited functionality. Apply for Basic Access at ads.google.com → Tools & Settings → API Center.

### Install the MCP Server

```bash
pip install git+https://github.com/itallstartedwithaidea/google-ads-mcp.git
```

### Configure Credentials

**Option 1: Environment variables**

```bash
export GOOGLE_ADS_DEVELOPER_TOKEN=your-developer-token
export GOOGLE_ADS_CLIENT_ID=your-oauth-client-id
export GOOGLE_ADS_CLIENT_SECRET=your-oauth-client-secret
export GOOGLE_ADS_REFRESH_TOKEN=your-refresh-token
export GOOGLE_ADS_LOGIN_CUSTOMER_ID=1234567890
```

**Option 2: .env file**

Create `.env` in your project root:

```env
GOOGLE_ADS_DEVELOPER_TOKEN=your-developer-token
GOOGLE_ADS_CLIENT_ID=your-oauth-client-id
GOOGLE_ADS_CLIENT_SECRET=your-oauth-client-secret
GOOGLE_ADS_REFRESH_TOKEN=your-refresh-token
GOOGLE_ADS_LOGIN_CUSTOMER_ID=1234567890
```

**Option 3: Existing google-ads.yaml**

If you already use the Google Ads Python client library:

```env
GOOGLE_ADS_CREDENTIALS=/path/to/google-ads.yaml
GOOGLE_ADS_LOGIN_CUSTOMER_ID=1234567890
```

### Wire Up to Claude Code

Create `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "google-ads": {
      "type": "stdio",
      "command": "python",
      "args": ["-m", "ads_mcp.server"],
      "env": {
        "GOOGLE_ADS_CREDENTIALS": "${GOOGLE_ADS_CREDENTIALS}",
        "GOOGLE_ADS_LOGIN_CUSTOMER_ID": "${GOOGLE_ADS_LOGIN_CUSTOMER_ID}"
      }
    }
  }
}
```

Claude Code auto-discovers this file and loads the MCP server on startup.

### Wire Up to Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "google-ads": {
      "command": "python",
      "args": ["-m", "ads_mcp.server"],
      "env": {
        "GOOGLE_ADS_CREDENTIALS": "/path/to/google-ads.yaml",
        "GOOGLE_ADS_LOGIN_CUSTOMER_ID": "1234567890"
      }
    }
  }
}
```

---

## Step 3: Verify the Connection

Once installed, ask Claude:

> "List my accessible Google Ads accounts"

If the MCP server is configured correctly, Claude will query the API and return a list of your accounts. If you see an error, check the [FAQ](FAQ) page for troubleshooting.

---

## Step 4: Start Using

Here are some things to try:

| Task | What to Ask |
|---|---|
| Quick health check | "Give me a performance summary of my Google Ads account for the last 30 days" |
| Find wasted spend | "Show me search terms that are costing money but not converting" |
| Full audit | "Run a complete audit of my Google Ads account" |
| Budget math | "If I increase my daily budget to $100 with a $2.50 CPC and 3% conversion rate, what should I expect?" |
| Pause a campaign | "Pause the campaign called 'Brand - Old'" |

---

## What Works Without the API

Even without connecting the MCP server, you can use:

- **google-ads-math** — All PPC calculations work with numbers you provide
- **All skills** for strategy advice, best practices, and interpreting data you paste in
- **google-ads-audit** framework for reviewing exported spreadsheets

The API connection unlocks **live data access** — real-time queries, automated reporting, and write operations.

---

Next: [Architecture →](Architecture)
