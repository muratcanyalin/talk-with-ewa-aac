# Talk with Ewa: AAC Speech App for Nonverbal Kids

**Talk with Ewa** is a picture-and-voice AAC (augmentative and alternative communication) app for nonverbal and minimally verbal children: autism, speech delay, childhood apraxia of speech, Down syndrome, cerebral palsy. The child taps a picture and the phone says the word in a natural voice; cards line up into sentences on a communication board.

- Free to download; the first 40 card taps each day are free. Emergency cards (yes, no, help, water, toilet, pain, stop…), sentence reading and adding cards from your own photos are always free.
- Works offline. No ads on the communication board. No name, email or location asked; photos stay on the device.
- Cards and card voices in 21 languages.
- A communication tool, not therapy or medical treatment.

**Download: https://talkwithewa.com/i/mcp-github** (one link for every device: Android → Google Play, Amazon Fire → Amazon Appstore, iPhone/iPad → the website until the App Store version is live).

Website: https://talkwithewa.com · Stores: Google Play (live) and [Amazon Appstore](https://www.amazon.com/dp/B0HDLP921Y) (live). Current store status: https://talkwithewa.com/magazalar.json

Made by [KKTC Özel Eğitim](https://kktcozelegitim.com), a special education centre focused on autism.

## MCP servers for AI assistants

Two public, read-only [Model Context Protocol](https://modelcontextprotocol.io) servers let AI assistants answer questions about AAC, autism and special education from our published guides (21 languages), with source links. No sign-in, no API key. Streamable HTTP, protocol 2026-07-28 and earlier (stateless), 60 requests per minute.

| Registry name | Endpoint | What it covers |
|---|---|---|
| `com.talkwithewa/aac-guide` | `https://talkwithewa.com/mcp` | Talk with Ewa guides and verified app facts |
| `com.kktcozelegitim/special-education-guide` | `https://kktcozelegitim.com/mcp` | KKTC Özel Eğitim articles and services, plus Talk with Ewa facts |

### Connect

Any MCP client that supports remote HTTP servers:

```json
{
  "mcpServers": {
    "talkwithewa": { "type": "http", "url": "https://talkwithewa.com/mcp" },
    "kktcozelegitim": { "type": "http", "url": "https://kktcozelegitim.com/mcp" }
  }
}
```

- **Claude** (claude.ai, Desktop): Settings › Connectors › Add custom connector › paste the endpoint.
- **ChatGPT**: Settings › Connectors (developer mode) › add the endpoint as a remote MCP server.
- **Cursor / VS Code / Windsurf**: add the JSON above to the client's MCP settings.

### Tools

| Tool | Servers | Description |
|---|---|---|
| `search` | both | Full-text search of the guides in 21 languages; returns passages with links |
| `get_page` | both | Read one published page as plain text |
| `list_pages` | both | List published pages by site and language |
| `get_talk_with_ewa_facts` | both | Verified app facts: stores per device with a download link, free tier, privacy, languages |
| `check_talk_with_ewa_fit` | both | Honest fit check for a need, device and language (says when it is not a fit) |
| `get_center_services` | kktcozelegitim | The centre's real services and session rules |

Prompts and resources (`talkwithewa://facts/{lang}`, `kktcozelegitim://services/{lang}`) are also served. The tools never rank or compare other apps and never give medical advice.

### Machine-readable

- Server cards: https://talkwithewa.com/.well-known/mcp/server-card.json, https://kktcozelegitim.com/.well-known/mcp/server-card.json
- A2A agent cards: `/.well-known/agent-card.json` on both sites
- Registry entries: [`mcp/`](mcp/) (same as in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.talkwithewa))

### Listed on

[Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.talkwithewa) · [Serverdex](https://serverdex.io/server/com-talkwithewa-aac-guide) · [mcptry](https://mcptry.com/servers/com.talkwithewa/aac-guide) · [Glama](https://glama.ai/mcp/connectors/com.talkwithewa/aac-guide)

## About this repository

This repository holds public documentation only. The servers' source code is kept in a private repository. Questions and problems: open an issue here.

## License

Documentation in this repository: [MIT](LICENSE).
