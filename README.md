<div align="center">

<a href="https://kutayonur.dev"><img src="./assets/header.svg" alt="Kutay Onur — building multiplayer games and web tools" width="100%"></a>

<br>

[![Mezar Café](https://img.shields.io/badge/mezarcafe.com-a6f05a?style=for-the-badge&logo=googlechrome&logoColor=191f38)](https://mezarcafe.com)
[![Web Tools](https://img.shields.io/badge/tools.kutayonur.dev-c3b1ff?style=for-the-badge&logo=cloudflare&logoColor=191f38)](https://tools.kutayonur.dev)
[![Twinely](https://img.shields.io/badge/twinely.net-ff8fcf?style=for-the-badge&logo=svelte&logoColor=191f38)](https://twinely.net)
[![Portfolio](https://img.shields.io/badge/kutayonur.dev-191f38?style=for-the-badge&logo=aboutdotme&logoColor=white)](https://kutayonur.dev)
[![Email](https://img.shields.io/badge/Email-242b47?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kutay@kutayonur.dev)

</div>

## About me

```js
const kutay = {
  location:  "Warsaw, Poland",
  studying:  "Computer Science",
  building:  ["real-time browser games", "free web tools", "open-source dev tooling", "self-hosted services"],
  favorite:  "shipping things people actually use",
  languages: ["Türkçe", "English"],
};
```

## Mezar Café — my main project

<a href="https://mezarcafe.com"><img src="./assets/mezar-cafe.jpg" alt="Mezar Café: eleven free browser games" width="100%"></a>

**[mezarcafe.com](https://mezarcafe.com)** is an ad-free browser game café I build and run solo: **11 games** (8 real-time multiplayer + 3 daily solo puzzles) in **4 languages** (TR, EN, ES, PT), with **300+ registered players** and **1,000+ hours played**. One room code, up to 8 friends, no download and no signup required.

**Multiplayer (8):** Mezarpoly · Bluff · Hortlak · Mezar Pishti · Black Cat · Ludo · Sea Battle · Mezar Pool  
**Solo daily puzzles (3):** Mezar Sudoku · Mezar Mahjong · Mezar Blast

<table>
  <tr>
    <td width="50%"><img src="./assets/mezarpoly.jpg" alt="Mezarpoly board game"><br><div align="center"><b>Mezarpoly</b> · property trading board game</div></td>
    <td width="50%"><img src="./assets/pool.jpg" alt="Mezar Pool"><br><div align="center"><b>Mezar Pool</b> · 8-ball with a custom physics engine</div></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/hortlak.jpg" alt="Hortlak card game"><br><div align="center"><b>Hortlak</b> · fast color-matching card game</div></td>
    <td width="50%"><img src="./assets/sea-battle.jpg" alt="Sea Battle"><br><div align="center"><b>Sea Battle</b> · classic naval fleet hunt</div></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/mahjong.jpg" alt="Mezar Mahjong"><br><div align="center"><b>Mezar Mahjong</b> · 3D layered daily tile puzzle</div></td>
    <td width="50%"><img src="./assets/blast.jpg" alt="Mezar Blast"><br><div align="center"><b>Mezar Blast</b> · 8×8 daily block puzzle &amp; combos</div></td>
  </tr>
</table>

<details>
<summary><b>Under the hood</b></summary>
<br>

- **Server-authoritative** real-time engine in Python (`asyncio`, `aiohttp`, WebSockets): every move is validated on the server; clients only render
- Three bot difficulty levels tuned across thousands of simulated games so rooms never stall
- Vue 3 + Three.js client built **mobile-first** (360–390 px viewports and iOS Safari), with 57 custom achievements, 33 seat-colorable characters, and a Web Audio sound engine
- Hand-written 2D billiards physics (sliding/rolling friction, spin, cushion jaws, and pocket mouths)
- Stripe checkout &amp; webhooks, Google/Discord OAuth, WebAuthn passkeys for the admin console, hybrid 4-language AI chat moderation (`Gemini`), and nightly encrypted off-site backups
- Runs on Oracle Cloud ARM behind Cloudflare Pages &amp; Tunnel, guarded by automated unit, Playwright UI, SEO, and security test suites

</details>

## Other projects

| Project | What it is | Stack |
|:--|:--|:--|
| **[CodeAtlas](https://github.com/kutyfuty/codeatlas)** | Open-source architecture guardrails for human- and AI-written code: call graph, blast radius, layer rules, cycle checks in CI, and an MCP server. Zero dependencies. | `Python` `CLI` `MCP` |
| **[tools.kutayonur.dev](https://tools.kutayonur.dev)** | 26 free, no-signup browser utilities: on-device background remover, PDF studio, GIF maker, dual-catalog playlist transfer, video downloader, and animated QR studio | `Python` `Flask` `JavaScript` |
| **[Twinely](https://twinely.net)** | Shared calendar PWA with a Rust API and a public OAuth 2.1 / MCP server so AI assistants can manage events with role-based privacy | `Rust` `SvelteKit` `SQLite` |
| **[mezarbot](https://github.com/kutyfuty/mezarbot)** | Self-hosted Discord bot for Mezar Café: stutter-free music with SoundCloud fallback, private voice rooms, moderation, and voice stats (TR/EN) | `Python` `discord.py` `Docker` |
| **[discord-music-bot](https://github.com/kutyfuty/discord-music-bot)** | Dedicated self-hosted music bot: YouTube, Spotify, SoundCloud, live lyrics, and two voice channels at once | `Python` `FFmpeg` |

## GitHub activity

<div align="center">

<img src="./profile-summary-card-output/tokyonight/0-profile-details.svg" alt="Profile details" width="100%">

<img src="./profile-summary-card-output/tokyonight/3-stats.svg" alt="Stats" width="49%">
<img src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" alt="Top languages" width="49%">

</div>

<div align="center">
<sub>Come play a round at <a href="https://mezarcafe.com">mezarcafe.com</a></sub>
</div>
