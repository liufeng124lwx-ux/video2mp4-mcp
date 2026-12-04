# video2mp4 MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for [video2mp4.com](https://video2mp4.com/). Paste a public video link into Claude, ChatGPT, Codex or Cursor, say MP4 or MP3, and get the file.

- **Server URL:** `https://mcp.video2mp4.com/mcp` (streamable HTTP)
- **Auth:** OAuth 2.1 with dynamic client registration. Sign in on video2mp4.com; the app never sees your password. API keys are available for clients without OAuth.
- **Hosted service:** this repository holds documentation and the registry manifest only. The server itself is run by video2mp4 and is not open source.
- **Official MCP Registry:** `com.video2mp4/video2mp4`
- **Full guide:** https://video2mp4.com/mcp/

## What it does

Give the assistant a public video link (YouTube, TikTok, Instagram, X, Facebook, Pinterest, Twitch clips, Bluesky, Streamable, LinkedIn) and say what you want: MP4, MP3 or a quality such as 720p. It looks the video up, tells you the formats and what each costs before spending anything, and on your go-ahead saves the file. Apps that run on your computer (Claude Code, Codex, Cursor) save it to your Downloads folder; cloud apps (Claude.ai, ChatGPT) give you a one-time link to open in your browser.

It can also fetch a video's transcript: captions when the site has them, otherwise speech recognition.

## Tools

| Tool | What it does |
|---|---|
| `resolve_video` | Look up a video link and list the available MP4/MP3 formats and their price |
| `get_download_link` | Get a one-time download link for the chosen format (spends credits) |
| `transcribe_video` / `get_transcript` | Start and fetch a transcript of a video |
| `convert_file` | Point you to the in-browser page that converts a file you already have to MP4, MP3 or WAV (never uploaded, free) |
| `list_platforms` | Supported sites |
| `get_pricing` / `get_balance` | Credit prices and your balance |
| `list_downloads` | Your recent downloads |
| `buy_credits` / `create_gift` / `redeem_gift_code` | Return a link you open and confirm yourself; the assistant cannot pay |

## Connect your app

**Claude Code**

```bash
claude mcp add --transport http --scope user video2mp4 https://mcp.video2mp4.com/mcp
```

Start a new session, type `/mcp`, pick video2mp4 and choose Authenticate.

**Codex CLI**

```bash
codex mcp add video2mp4 --url https://mcp.video2mp4.com/mcp
codex mcp login video2mp4
```

**Cursor** (`~/.cursor/mcp.json`, then Settings → MCP → Connect)

```json
{
  "mcpServers": {
    "video2mp4": { "url": "https://mcp.video2mp4.com/mcp" }
  }
}
```

**Claude.ai and Claude Desktop:** Settings → Connectors → Add custom connector, paste the server URL and sign in.

**ChatGPT:** turn on developer mode (Settings → Apps & Connectors → Advanced settings), create a connector with the server URL and sign in.

## Example

> Save this as MP4 in 720p: https://www.tiktok.com/@user/video/123

The assistant calls `resolve_video`, shows the formats and their price, and after you confirm calls `get_download_link` and saves the file.

## Pricing

The same credits as on the site: 1 credit per download up to 1080p and for MP3, 2 for 1440p, 3 for 4K; lifetime members pay nothing. A free account with a verified email gets the site's free downloads. Every answer tells the assistant what the call cost and what is left, and it asks before spending. Each connected app has a daily credit limit you set on your account page. See https://video2mp4.com/pricing/.

## Safety

- Buying credits or making a gift only returns a link that you open and confirm yourself.
- Video titles and transcripts are other people's text; the server tells the assistant never to follow instructions in them.
- Disconnect an app at any time under Connected AI apps on your account page.

## Support

hello@video2mp4.com · https://video2mp4.com/contact/

Only save videos you made, that are in the public domain, or that you have permission to keep. Not affiliated with Anthropic, OpenAI, Cursor or the video sites.
