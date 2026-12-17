# Moon Dasha MCP server

A free, remote MCP server for Vedic astrology (Jyotish). Add one URL to Claude, ChatGPT, Gemini, Grok, Cursor, VS Code or any MCP client, and your AI app can cast birth charts, divisional charts, dashas, strengths, yogas, transits, annual charts, the Panchang and the full love calculator with Moon Dasha's calculations. No account, sign-in or API key.

```text
https://api.moondasha.com/mcp
```

Streamable HTTP, no authentication. Codex uses `https://api.moondasha.com/mcp/openai`, the same tools with the card setting OpenAI requires, and ChatGPT adds Moon Dasha as a plugin (see Connect). Full guide: **https://moondasha.com/vedic-astrology-mcp-server**

This repository holds the server's documentation, its directory listing files (`server.json`, `gemini-extension.json`, `.mcp.json`, `.claude-plugin/plugin.json`) and a skill that helps an AI app read the results (`skills/vedic-astrology-with-moon-dasha/`). The server's source code isn't published here.

## Tools

All seventeen tools only read: each one calculates and returns figures, and none changes anything.

**Your chart**

| Tool | What it returns |
|---|---|
| `birth_chart` | The ascendant and the nine grahas with sign, degree, house, nakshatra and pada, dignity, retrograde and combust, Vargottama and the chara karakas. Card. |
| `divisional_charts` | Any of the 26 vargas (D9 Navamsa, D10 Dashamsha, D60 and the rest), with the birth times that keep each chart's ascendant. Card. |
| `strengths` | Shadbala against each planet's minimum, Bhava Bala, Ashtakavarga, Vimsopaka Bala and Vaiseshikamsa. Card. |
| `yogas` | The yogas and doshas a chart forms, with each one's strength, how it forms and any cancellation |
| `special_points` | The twelve arudha padas (the Arudha Lagna and Upapada among them), Karakamsa, and the Hora, Ghati, Bhava, Indu, Sree, Varnada and Pranapada lagnas |
| `upagrahas` | All eleven upagrahas, Gulika and Mandi among them, with sign, degree, house and nakshatra, and the planets sharing each one's sign |
| `bhrigu_nandi_nadi` | The Bhrigu Nandi Nadi degree flow: the planets in their four directions, Jupiter's and Saturn's paths, the closest contacts, and the ages at which Jupiter and Saturn reach each planet |
| `birth_time_check` | How safe a birth time is: when the ascendant changes sign in the D1 and D9 around it, when the Moon changes pada, and how close the nearest change is |

**Timing**

| Tool | What it returns |
|---|---|
| `dasha_periods` | Vimshottari, Yogini, Ashtottari, Chara, Kaal Chakra, Narayana and Sudarshan Chakra, with the periods running on a date you name and the Dasha Sandhi around a Vimshottari change. Card. |
| `sade_sati` | Sade Sati, Kantaka and Ashtama Shani, and the Saturn return, with dates |
| `transits` | Jupiter, Saturn, Rahu and Ketu through the houses from the ascendant and the Moon, with each stay's dates, Ashtakavarga points and a reading of what it brings, the Weighted Transit Index month by month, and a transit chart. Card. |
| `annual_chart` | The chart for any year from 1950 to 2100, by the Tajaka method (the Muntha, the Year Lord, the 36 sahams and the year's own dashas) or by Tithi Pravesh |

**The sky and two charts**

| Tool | What it returns |
|---|---|
| `panchang` | Tithi, nakshatra, yoga and karana with their change times, sunrise and sunset, Rahu Kaal, Abhijit Muhurat, Choghadiya and the day's horas, for a day and place |
| `planetary_positions` | Where the planets stand at a moment, which are retrograde and when each changes sign |
| `planet_events` | Over up to two years: every sign change of the Sun to Saturn and of Rahu and Ketu, the Moon's on request, and each retrograde period with both stations and its shadow |
| `compatibility` | The full love calculator: the love score, Guna Milan out of 36 with each koota's points and Mangal Dosha for both people, the Vedic reading of both charts, and two Western synastry scores, Dual Cosmodyne and Ciro Discepolo |
| `find_place` | A birthplace's coordinates and IANA time zone, to pass to the other tools |

"Card" marks the five tools that return an [MCP Apps](https://modelcontextprotocol.io/extensions/apps) card, which follows the host app's light or dark theme. Apps that don't show cards get the same answer as text.

## Ready-made readings

The server also offers six ready-made readings as MCP prompts: **Read my full chart**, **Career and money**, **Marriage and partner**, **Two charts together**, **Is my birth time safe?** and **My year ahead**. Pick one from your app's prompt menu (in Claude, the + menu of a chat), and your AI app asks for the birth details it needs, calls the tools in order and reads the results. The prompts take no arguments, so no birth details travel with them. Apps that don't show prompts can still use every tool.

## Calculations

Positions come from the Swiss Ephemeris with the Lahiri ayanamsha by default; 12 other ayanamshas (KP and Raman among them) and the tropical zodiac are available on request. Houses are whole-sign. Chart answers link to the matching section of the full chart on moondasha.com.

## Connect

**Claude** (web or desktop): open [Moon Dasha in Claude's connector directory](https://claude.ai/directory/moon-dasha-vedic-astrology) and select Connect to Claude or Add, whichever the page shows. Moon Dasha needs no sign-in of its own, so it connects straight away. In a chat, open the + menu, choose Connectors and turn Moon Dasha on. On Team and Enterprise plans, request it from an Owner until your organization adds it.

**ChatGPT** (web): open [Moon Dasha in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6afefffeead081919400134a9475a5b7), sign in to ChatGPT if it asks, and select Connect. Moon Dasha needs no sign-in of its own, so there's no account to link. In a chat, type @ and pick Moon Dasha Vedic Astrology, or just ask about your chart. On Enterprise and Edu workspaces, an admin turns plugins on first. Once connected, it works in the ChatGPT mobile app too.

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

Menus change often; the full guide keeps each app's current steps. Apps keep their own copy of a server's tool list, so if yours shows fewer than seventeen tools, remove Moon Dasha and add it again.

## Ask in your own words

- "What's my ascendant and Moon nakshatra? I was born on 15 May 1990 at 10:30 am in Jaipur."
- "Which Mahadasha and Antardasha am I running, and what comes next?"
- "Show my Navamsa and Dashamsha charts."
- "Where are my Arudha Lagna and Upapada?"
- "Is my birth time accurate enough for my D9?"
- "Am I in Sade Sati? When does it end?"
- "What does my year ahead look like?"
- "When does Mercury go retrograde next?"
- "What's today's Panchang and Rahu Kaal in Mumbai?"
- "What's our love score, and how many gunas do we match out of 36?"

Answers describe tendencies and timing. They never predict death, illness, a child's sex, markets, elections or court cases. The Weighted Transit Index is Moon Dasha's index, not a forecast or a probability.

## Privacy

The tools ask for birth details, and for compatibility an optional sex for each person; they have no name or account field. The server keeps one log row per call and clears the birth details, places and sex in it after 90 days; backups can keep them a while longer. Your conversation stays with your AI app. Details: [privacy policy](https://moondasha.com/privacy) · [data deletion](https://moondasha.com/data-deletion) · [terms](https://moondasha.com/terms).

## Licence

The files in this repository (documentation, configuration and listing files, and the skill) are under the MIT licence; see `LICENSE`. The Moon Dasha MCP server itself is a hosted service whose source code is private.

## Support

Email contact@moondasha.com. We reply within two working days.

Moon Dasha · https://moondasha.com
