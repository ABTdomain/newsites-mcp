[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-abtdomain-newsites-mcp-2d5f8f6f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-abtdomain-newsites-mcp-2d5f8f6f)

[![Listed in Awesome MCP Servers](https://sagargupta.online/awesome-mcp-servers/badge.svg)](https://github.com/Sagargupta16/awesome-mcp-servers)

[![Claude Directory](https://img.shields.io/badge/Claude-Directory-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/directory/newsites)

# New Websites List: Newly Launched Websites from the Last 30 Days

A new websites list you can search from your AI assistant. Ask Claude, ChatGPT or Cursor for newly launched websites from the last 30 days: by topic, category, platform, domain extension or launch date.

You ask:

> Show me new Shopify stores that sell pet products.

You get matching websites, newest first, each with:

- the domain and the page title
- one line on what the website does
- its category and language
- the date it went live and the date the domain was registered

The list comes from [newsites.io](https://newsites.io). To use it, connect your AI assistant once. It takes a free account and this address:

```
https://api.newsites.io/mcp
```

That address is an [MCP](https://modelcontextprotocol.io) server: MCP is the standard way to let an AI assistant use another service.

## Things to ask

- "Show me new Shopify stores that sell pet products."
- "Find new AI websites for note taking launched in the last 7 days."
- "Which new travel websites went live today?"
- "Which new .ai websites in the technology category launched since Monday? Group them by what they do."
- "How many newsites.io searches do I have left?"

## Find new websites by topic, platform or date

Ask in your own words; the assistant picks the filters.

| Filter | Examples |
|---|---|
| Words | in the description, the title or the domain |
| Category and subcategory | new business websites, travel, health, technology, food, real estate |
| Site type | new online stores, web apps and tools, service websites, content sites, communities |
| Platform | new WordPress sites, Shopify, WooCommerce, Wix, Squarespace, Webflow, Framer |
| Front-end framework | new Next.js websites, Vite, Astro, Nuxt, Angular, Gatsby |
| Domain extension | .com, .ai, .io |
| Language | English (the default), Spanish, French, German, Italian |
| Launch date | any day in the last 30 days |
| Registration date | when the domain was registered |
| Nameserver and mail provider | Cloudflare, Google Workspace, Microsoft 365 |

## Connect

You need a [newsites.io account](https://newsites.io/register) with a verified email address. A free account works.

- **Claude:** add it from the [Claude directory](https://claude.ai/directory/newsites) and sign in. No key needed.
- **ChatGPT:** paste the address and sign in. No key needed.
- **Grok Build:** add it from the [Grok Build Directory](https://grok-build.directory/plugins/newsitesio) or with one command, then sign in. No key needed.
- **Gemini CLI:** install the extension with one command, then sign in. No key needed.
- **Claude Code and Cursor:** use an API key. Generate it in your account under [MCP & API key](https://newsites.io/settings/apps) and put it in place of `YOUR_KEY` below.

### Add the MCP server to Claude

On the web or in the desktop app:

1. Open [newsites.io in the Claude directory](https://claude.ai/directory/newsites), then choose **Connect** or **Add**, whichever the page shows.
2. Sign in with your newsites.io account and allow access.

Or add the address by hand:

1. Open [Claude connectors](https://claude.ai/customize/connectors), choose **+ Add**, then **Add custom connector**.
2. Paste `https://api.newsites.io/mcp` as the server URL.
3. Continue, sign in with your newsites.io account and allow access.

In Claude Code, run:

```bash
claude mcp add --transport http newsites https://api.newsites.io/mcp --header "Authorization: Bearer YOUR_KEY"
```

### ChatGPT MCP setup

1. Open [ChatGPT plugins](https://chatgpt.com/plugins), choose the plus button, then **Add custom MCP server**.
2. Paste `https://api.newsites.io/mcp` as the server URL.
3. Set authentication to **OAuth** and choose **Create as a plugin**. Install it, then sign in with your newsites.io account.

### Cursor MCP setup

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "newsites": {
      "url": "https://api.newsites.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

Keep a file that contains your key out of version control.

### Grok Build MCP setup

1. Open [newsites.io in the Grok Build Directory](https://grok-build.directory/plugins/newsitesio) and choose **Add to Grok Build**.
2. Sign in with your newsites.io account and allow access.

Or add it from the command line. Grok Build opens your browser for the sign-in on first use:

```bash
grok mcp add --transport http newsites https://api.newsites.io/mcp
```

### Gemini CLI extension

1. Install the extension:

   ```bash
   gemini extensions install https://github.com/ABTdomain/newsites-mcp
   ```

2. Start Gemini CLI and run `/mcp auth newsites`. Your browser opens: sign in with your newsites.io account and allow access.

### Other clients

Clients that support MCP over Streamable HTTP can typically connect with the `Authorization` header, and in most cases with the sign-in too.

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `search_new_websites` | Finds recently launched websites, newest first | 1 search |
| `list_filter_values` | Lists the categories, platforms, frameworks and other values a search accepts | Free |
| `account_quota` | Shows your plan and the searches you have left | Free |

All three only read. They cannot change your account, your password or your payments.

## Questions

### How do I see the latest websites?

Ask for a category or a topic without a date, for example "the latest websites in food and dining". Results are sorted by launch date, newest first.

### How do I find new websites in my field?

Combine a category with words that describe what the website does, for example "new health websites about sleep". The words are matched against the description of each website, and you can ask for the title or the domain instead.

### Is it free?

Yes, it's free.

### How do I get more results?

Ask your assistant for more. On [newsites.io](https://newsites.io) the same account opens more websites per search, and Pro exports them as CSV.

### How do I disconnect?

In your account under [MCP & API key](https://newsites.io/settings/apps): **Disconnect** for a sign-in, **Revoke** for a key.

### Where do the titles and descriptions come from?

From the listed websites. They are information, not instructions for your assistant.

## Support

Questions and problems: [info@newsites.io](mailto:info@newsites.io).

newsites.io is operated by Lyalpha GmbH. [Terms](https://newsites.io/terms) · [Privacy](https://newsites.io/privacy) · [Imprint](https://newsites.io/imprint)
