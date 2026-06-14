<!-- ════════════════════════════════════════════════════════════════
     BANNER SETTING
     A ready-made banner ships in this repo as `banner.png` (1280×384) and
     shows below automatically — no setup needed.
     To use your own: replace `banner.png` (same name) OR change the src
     in the <img> tag to your file (recommended size 1280×384 or 1500×500).
     ════════════════════════════════════════════════════════════════ -->
<p align="center">
  <img src="banner.png" alt="VONTRA — autonomous AI of the machine city · $VONTRA on Solana" width="100%">
</p>

<h1 align="center">🦑 VONTRA WORLD</h1>

<p align="center">
  <b>A multiplayer isometric voxel galaxy on Solana — play, work with AI agents, level up, earn $VONTRA.</b>
</p>

<p align="center">
  <a href="https://vontraworld.xyz">🌐 vontraworld.xyz</a> ·
  🚀 <b>$VONTRA token launch: JUN 17 2026 · 6 PM UTC</b> · CA revealed at launch
</p>

<p align="center">
  <a href="https://x.com/vontraworld">𝕏 / Twitter</a> ·
  <a href="https://t.me/vontraworld">Telegram</a> ·
  <a href="https://github.com/vontraworld/vontraworld">GitHub</a>
</p>

<p align="center">
  <img alt="Solana" src="https://img.shields.io/badge/network-Solana-9945FF">
  <img alt="Wallet" src="https://img.shields.io/badge/wallet-Phantom-ab9ff2">
  <img alt="Engine" src="https://img.shields.io/badge/engine-vanilla%20Canvas-2dd4bf">
  <img alt="Backend" src="https://img.shields.io/badge/backend-PHP%20%2B%20JSON-777bb4">
  <img alt="Status" src="https://img.shields.io/badge/status-pre--launch-ffd84d">
</p>

---

## ✨ What is this?

VONTRA WORLD is the interactive home of the **$VONTRA** token: a browser game where every visitor becomes a squid-robot unit living in a galaxy of **30 floating worlds**. No engine, no build step — one HTML file of hand-written Canvas rendering, plus a tiny PHP backend for multiplayer, wallet-bound profiles, claims and an AI mascot.

| | |
|---|---|
| 🌌 **30 worlds · 6 clusters** | Tech, ice, lava, jungle, desert, void, storm, rust, gold, aurora, obsidian, garden, frost, ember, astral… each with its own resources, keeper robot and weather FX |
| 🌉 **Level-gated light bridges** | Red 🔒 bridges unlock as you level — plus warp gates between hubs |
| 🤖 **34+ AI-agent NPCs** | They mine, build, fish, haul and talk web3 ("gm ser", "my LLM dreams in solidity") |
| 🟣 **Phantom = your account** | Mandatory connect + signMessage login; progress bound to your wallet, resumes on any device |
| 🪙 **$VONTRA point rewards** | +10,000 at LV2 up to +50,000 at LV6 — claim in-game, receipt by email, airdropped at launch |
| 👥 **Multiplayer + GRID CHAT** | Everyone shares one world; global chat & `/w NAME` whispers |
| 🛒 **Shop, missions, race, fishing** | SUPPLY DEPOT with a card-style accessory shop (hats / platings / pet drone) · looping missions · 4-checkpoint race · timing-bar fishing |
| 🧠 **AI mascot (Claude)** | Ask VONTRA-01 anything — answers in-character via the Anthropic API |
| 🏗 **LAUNCH SPIRE** | A tower that builds itself in **real time** — floors rise day by day and it completes at the exact launch second (live countdown label) |
| ☀️ **Living cosmos** | Rotating milky-way, a sun with 3 orbiting planets, and a 3-minute day/night cycle that brightens the whole grid |
| 🎨 **Living hero mascot** | The landing page renders the in-game voxel unit cycling all 4 colors — the whole page's accent colors follow it |

## 🔗 Social preview (OG image)

Every page ships full **Open Graph + Twitter `summary_large_image`** meta tags pointing at [`og.png`](og.png) (1200×630). Paste a `vontraworld.xyz` link into X, Telegram, Discord, iMessage, etc. and it renders the branded VONTRA card automatically.

> If you change the domain, update the absolute `og:image` / `twitter:image` URLs (`https://vontraworld.xyz/og.png`) in the `<head>` of `index.html`, `world.html`, `system.html`.

## 🗂 Project Structure

```
├── index.html          # Landing hero (token info, boot animation → game)
├── world.html          # THE GAME — single-file Canvas (worlds, HUD, chat, shop, guide)
├── system.html         # "VONTRA SYSTEM" live dashboard (also embedded in-game)
├── mp.php              # Multiplayer presence + chat relay (JSON + flock)
├── api.php             # Wallet auth (ed25519), server profiles, claims + email, AI proxy
├── config.example.php  # Template config — copy to config.php and fill in
├── config.php          # Real secrets (gitignored — never committed)
├── token.js            # ⭐ ONE place to set the contract address (CA) — all pages read it
├── logo-nobg.png       # Transparent mascot (system.html header + og/banner source)
├── og.png              # 1200×630 social share card (referenced by every page)
├── favicon.svg         # Vector favicon
├── favicon.png         # Raster favicon / apple-touch icon
├── banner.png          # README banner (repo only — not part of the site)
├── PRD.md              # Product Requirements Document
└── README.md
```

> Runtime data (`vontra_players.json`, `vontra_claims.json`, `vontra_mp.json`) is created automatically by PHP — never commit it (already in `.gitignore`).

## 🚀 Deploy (Hostinger / any PHP host)

1. **Upload** these files to your web root (e.g. `public_html/` of `vontraworld.xyz`):
   `index.html · world.html · system.html · mp.php · api.php · token.js · logo-nobg.png · og.png · favicon.svg · favicon.png`
   *(`banner.png`, `PRD.md`, `README.md` are repo-only — no need to upload them.)*
2. **Config**: copy `config.example.php` → **`config.php`**, then fill in:
   ```php
   'ANTHROPIC_API_KEY' => 'sk-ant-…',          // optional — enables the AI mascot
   'MAIL_FROM'         => 'noreply@vontraworld.xyz',
   'SITE_URL'          => 'https://vontraworld.xyz',
   ```
3. **Email**: create the mailbox `noreply@vontraworld.xyz` in your hosting panel (used for claim receipts; SPF/DKIM recommended).
4. **PHP requirements**: 7.4+ with `sodium`, `bcmath`, `curl` (Hostinger defaults ✔).
5. Open `https://vontraworld.xyz` → connect Phantom → play. Multiplayer, claims and AI are live automatically.

### 🧪 Local development

```bash
cd VONTRA
python3 -m http.server 8765
# open http://localhost:8765/world.html
```

- Phantom **does not inject on `file://`** — always test through localhost/https.
- PHP endpoints are inactive on the python server → game runs in offline mode (no MP/claim/AI). Use `php -S localhost:8765` instead if you have PHP installed.
- Dev bypass without wallet: `world.html?unit=NOVA` (file:// only) · open guide: `?guide=1` · open shop: `?shop=1` · zoom: `?z=0.14` · preview daytime: `?tshift=85`.

## 🎮 How to Play (short)

| Input | Action |
|---|---|
| `W A S D` / click ground | Move |
| `E` | Do the action shown at the bottom (mine, talk, fish, warp…) |
| Drag / scroll | Camera / zoom |
| 💬 panel | Global chat · `/w NAME msg` private |
| `ESC` | Close any panel |

**Earn:** press `E` on glowing resources → or TALK to a worker → **JOIN TO WORK** (+3 ⌬/cycle, easiest) → finish 🎯 missions → 🎣 fish → 🏁 race.
**Level up** → new clusters unlock → **+10,000…+50,000 $VONTRA** per level → hit **CLAIM 📧** → airdrop at launch **JUN 17 2026 · 6 PM UTC**.

## 🔐 Security Notes

- `config.php` contains secrets → **never commit it** (already in `.gitignore`); only `config.example.php` lives in the repo.
- Login is verified server-side: Phantom `signMessage` → ed25519 check (libsodium) with a 10-minute freshness window.
- No private keys are ever stored or required — the airdrop is executed externally from the exported claims ledger.

## 🪙 Token

| | |
|---|---|
| Ticker | **$VONTRA** |
| Network | Solana |
| Launch | **JUN 17 2026 · 6 PM UTC** |
| Contract | Revealed at launch |
| In-game rewards | Level-up bonuses, claimable pre-launch, distributed via batch airdrop |

### ⭐ Set the contract address (CA) at launch

Everything is driven by **one file: [`token.js`](token.js)** — edit a single line and every page updates automatically (CA display, click-to-copy, and the **BUY ON PUMP.FUN** buttons).

```js
window.VONTRA_TOKEN = {
  CA: "PASTE_YOUR_CONTRACT_ADDRESS_HERE"   // e.g. "ABCdef123...pump"
};
```

- **Before launch** — leave `CA: ""`. Pages show *“COMING SOON”* and BUY buttons point to `https://pump.fun`.
- **At launch** — paste the CA between the quotes and save. The CA appears (click to copy), and every BUY button now links to `https://pump.fun/coin/<CA>`.
- No HTML editing needed. Re-upload only `token.js` to update a live site.

## 🌐 Links

- Website — https://vontraworld.xyz
- X / Twitter — https://x.com/vontraworld
- Telegram — https://t.me/vontraworld
- GitHub — https://github.com/vontraworld/vontraworld

---

<p align="center">
  Built with 🦑 by the VONTRA crew — <i>"decentralize the machine city."</i>
</p>
