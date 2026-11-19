# Moon Dasha MCP server

A free, remote MCP server for Vedic astrology (Jyotish). Add one URL to Claude, ChatGPT, Gemini, Grok, Cursor, VS Code or any MCP client, and your AI app can cast birth charts, divisional charts, dashas, strengths, yogas, transits, the Panchang and Guna Milan with Moon Dasha's calculations. No account, sign-in or API key.

```text
https://api.moondasha.com/mcp
```

Streamable HTTP, no authentication. ChatGPT and Codex use `https://api.moondasha.com/mcp/openai`, the same tools with the card setting OpenAI requires. Full guide: **https://moondasha.com/vedic-astrology-mcp-server**

This repository holds the server's documentation, its directory listing files (`server.json`, `gemini-extension.json`, `.mcp.json`, `.claude-plugin/plugin.json`) and a skill that helps an AI app read the results (`skills/vedic-astrology-with-moon-dasha/`). The server's source code isn't published here.

## Tools

All eleven tools only read: each one calculates and returns figures, and none changes anything.

| Tool | What it returns |
|---|---|
| `find_place` | A birthplace's coordinates and IANA time zone, to pass to the other tools |
| `birth_chart` | The ascendant and the nine grahas with sign, degree, house, nakshatra and pada, dignity, retrograde and combust, Vargottama and the chara karakas. Card. |
| `divisional_charts` | Any of the 26 vargas (D9 Navamsa, D10 Dashamsha, D60 and the rest), with the birth times that keep each chart's ascendant. Card. |
| `strengths` | Shadbala, Bhava Bala, Ashtakavarga, Vimsopaka Bala and Vaiseshikamsa. Card. |
| `dasha_periods` | Vimshottari, Yogini, Ashtottari, Chara, Kaal Chakra, Narayana and Sudarshan Chakra, with the periods running on a date you name. Card. |
| `yogas` | The yogas and doshas a chart forms, how each forms and any cancellation |
| `sade_sati` | Sade Sati, Kantaka and Ashtama Shani, and the Saturn return, with dates |
| `transits` | Jupiter, Saturn, Rahu and Ketu through the houses, with sign changes, stations and a transit chart. Card. |
| `panchang` | Tithi, nakshatra, yoga, karana, sunrise and sunset, Rahu Kaal, muhurtas and horas for a day and place |
| `planetary_positions` | Where the planets stand at a moment, which are retrograde and when each changes sign |
| `compatibility` | Guna Milan out of 36 with Mangal Dosha for each person, and Dual Cosmodyne |

"Card" marks the five tools that return an [MCP Apps](https://modelcontextprotocol.io/extensions/apps) card, which follows the host app's light or dark theme. Apps that don't show cards get the same answer as text.

Positions come from the Swiss Ephemeris with the Lahiri ayanamsha by default; 12 other ayanamshas (KP and Raman among them) and the tropical zodiac are available on request. Houses are whole-sign. Chart answers link to the matching section of the full chart on moondasha.com.

## Connect

**Claude** (web or desktop): open Plugins in the sidebar and show its connectors (on some accounts it's Customize, then Connectors). Select Add, then Custom, then Web (or Add custom connector). Name it Moon Dasha, paste the URL, keep No sign-in, and select Add. In a chat, turn it on from the + menu under Connectors.

**ChatGPT** (web): open Plugins, select +, then Add custom MCP server. Name it Moon Dasha, paste `https://api.moondasha.com/mcp/openai` (ChatGPT's own address) and choose no authentication. In a chat, type @ and pick Moon Dasha.

**Gemini** (web, personal Google account): on gemini.google.com open Customize, then Connectors. Select Custom, paste the URL, accept the custom-app notice and select Connect. In a chat, type @ and pick Moon Dasha.

**Grok** (web): go to grok.com/connectors, select New Connector, then Custom, and paste the URL. No sign-in or API key.

**Claude Code**

```bash
claude mcp add --transport http moondasha https://api.moondasha.com/mcp
```

**Codex**

```bash
codex mcp add moondasha --url https://api.moondasha.com/mcp/openai
```

**Gemini CLI**

```bash
gemini mcp add --transport http moondasha https://api.moondasha.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "moondasha": { "url": "https://api.moondasha.com/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "moondasha": { "type": "http", "url": "https://api.moondasha.com/mcp" } } }
```

**Any app that runs only local servers**

```bash
npx -y mcp-remote https://api.moondasha.com/mcp
```

Menus change often; the full guide keeps each app's current steps.

## Ask in your own words

- "What's my ascendant and Moon nakshatra? I was born on 15 May 1990 at 10:30 am in Jaipur."
- "Which Mahadasha and Antardasha am I running, and what comes next?"
- "Show my Navamsa and Dashamsha charts."
- "Am I in Sade Sati? When does it end?"
- "What's today's Panchang and Rahu Kaal in Mumbai?"
- "How many gunas do we match out of 36?"

Answers describe tendencies and timing. They never predict death, illness, a child's sex, markets, elections or court cases.

## Privacy

The tools ask for birth details and have no name or account field. The server keeps one log row per call and clears the birth details and places in it after 90 days; backups can keep them a while longer. Your conversation stays with your AI app. Details: [privacy policy](https://moondasha.com/privacy) · [data deletion](https://moondasha.com/data-deletion) · [terms](https://moondasha.com/terms).

## Licence

The files in this repository (documentation, configuration and listing files, and the skill) are under the MIT licence; see `LICENSE`. The Moon Dasha MCP server itself is a hosted service whose source code is private.

## Support

Email contact@moondasha.com. We reply within two working days.

Moon Dasha · https://moondasha.com
