# Changelog

All notable changes to the **ZiBO Ecosystem** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and starting with **ZiBO V2**, this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) (`vMAJOR.MINOR.PATCH`).

---

# ZiBO V2 (`v2.0.0` → `v2.2.1` • Dec 2025 – Present)

## [2.2.1] - 2026-12-15

### Added
- **Native Fluxer Custom Emojis:** Added a dedicated Fluxer custom emoji registry and automated emoji translation inside the Fluxer reply sanitizer so embeds and commands render with full ZiBO visual identity on Fluxer.
- **Dynamic Fluxer Bot Invite Generator:** Added dynamic invite link generation across the bot and API using required Fluxer permissions.

### Changed
- **Rich `&profile` Parity:** Aligned the Fluxer `&profile` command output and visuals with the Discord `/profile` experience.
- **Semantic Versioning Alignment:** Standardized ecosystem release versioning to SemVer `2.2.1` across both Discord and Fluxer live status rotations.

---

## [2.2.0] - 2026-12-15

### Added
- **Fluxer Platform Integration:** Integrated `@fluxerjs/core` into the ZiBO bot engine, bringing ZiBO natively to the Fluxer platform alongside Discord.
- **Unified `CommandContext` Architecture:** Refactored core commands (economy, general, Inter-Chat, Minecraft, and admin) onto a unified cross-platform `CommandContext` abstraction with a dedicated Fluxer payload sanitizer.
- **Discord ↔ Fluxer Account Linking (`&link`):** Implemented cross-platform account synchronization secured by a Dual-Auth verification flow, complete with a dedicated sync banner and a **Profile** tab in ZiBO Accelerate.

### Fixed
- **Local Feature Banners:** Migrated feature embed banners (Economy, Inter-Chat, ZiBO Craft, Account Sync) to local bundled assets to resolve external image hosting display issues.
- **Fluxer URL Previews:** Improved URL formatting in Fluxer text messages to prevent unintended embed clutter.

---

## [2.1.0] - 2026-12-14

### Added
- **ZiBO Accelerate Multi-Language Support (i18n):** Full French (`FR`), English (`EN`), and Spanish (`ES`) localization across all pages of `zibobot.com`, along with editorial UI refinements, mobile optimization, and SEO indexing.
- **Public `/status` Telemetry Hub:** Launched live service health monitoring and 60-day historical uptime tracking on `zibobot.com/status`.
- **Vice City Visual Theme & Decrypt Module:** Introduced the Vice City visual theme across ZiBO Accelerate and Terminal Breaker, plus the interactive Decrypt module and upgraded VFX in Terminal Breaker.
- **Terminal Breaker Gameplay Expansion:** Added Daily Quests, Achievements, Spectator Mode, Emotes & Reactor VFX, additional playable cards, round banners, and a Performance Mode for mobile/low-power devices.
- **Ecosystem Notification System:** Added unified user notification preferences and in-app notifications across Accelerate and Terminal Breaker.

### Changed
- **Official Currency Rebrand (`ZC`):** Transitioned the ZiBO BanK virtual currency symbol from `€` to **`ZC` (ZiBO Coins)** across the ecosystem.

### Fixed
- **Terminal Breaker Multiplayer Stability:** Resolved cross-platform session concurrency issues, multi-socket edge cases, PVP shield handling, and mobile Activity display bugs.

---

## [2.0.0] - 2026-10-17

Complete ground-up modernization of the ZiBO ecosystem (initiated **December 31, 2025**) from a legacy JavaScript monolith to a 100% TypeScript and Vue 3 distributed architecture.

### Added
- **ZiBO Bot V2 (TypeScript & Discord.js v14):**
  - Rebuilt with strict TypeScript typing and a dependency-injected `ServiceContainer` architecture.
  - **Full Localization (`FR`, `EN`, `ES`):** Localized all commands, services, events, and utilities.
  - **ZiBO BanK & Economy V2:** Atomic balance operations, immutable transaction ledger, HD customizable virtual E-Cards (`/card`), peer-to-peer transfers, daily rewards, daily quests, inventory, and custom server shops with automated tax/revenue sharing.
  - **Inter-Chat Network V2:** Real-time webhook-powered cross-server chat with anti-phishing and content filtering, custom Inter-Chat display names and avatars, global moderation bans with autocomplete, maintenance toggles, and scheduled daily Inter-Chat quizzes.
  - **Discord App Store Subscriptions:** Native Lite (`2x` earnings, customization & shop discounts) and Premium (`4x` earnings, unlimited free customization, up to `-65%` E-Shop discounts) entitlement handling.
  - **Top.gg Voting System:** Automated vote webhook rewards with consecutive vote streak bonuses and deduplicated notifications.
  - **ZiBO Craft Integration:** Slash commands for Minecraft server status, player profiles, and account linking.
  - **User-Installable Commands:** Expanded command accessibility to Discord user-installable contexts.
- **ZiBO Connect API V2:** Strict n-tier Domain-Driven Design gateway (`Routes -> Middlewares -> Controllers -> Services -> Data Layer`), unified database topology eliminating V1 split-brain inconsistencies, stateless JWT authentication, dual Discord OAuth2 strategies, and real-time Socket.io gameplay rooms.
- **ZiBO Accelerate (`zibobot.com`):** New Vue 3 + Vite + Pinia web portal featuring the public showcase, command explorer, and live server/economy administration dashboard.
- **Terminal Breaker (`breaker.papiforcex.com`):** Launched the cyberpunk multiplayer arcade game for both web browsers and Discord Voice Activities.

---

# Generation 1 Archive (`v0.1` → `v9.1` • 2019 – 2025)

> Historical record reconstructed from legacy project archives and Generation 1 Git history (`Oct 2022 – Sep 2025`). Generation 1 used legacy sequential version numbering (`v0.1`–`v9.1`) prior to the V2 SemVer reset.

## [v9.1] - 2024-02 to 2025-09 (Final Generation 1 Era)
- **Minecraft Integration & Music Retirement (May 2025):** Added initial ZiBO Craft Minecraft commands and banner assets; permanently retired the legacy music feature from the main bot.
- **ZiBO AI & OpenAI Integration (Dec 2024 – May 2025):** Added GPT integration to user-installable commands, guild-based ZiBO AI assistant with discussion locking, and API-backed AI routing.
- **Guild Store & Inventory System (Mar 2025):** Introduced custom server shops, custom shop banners, role assignment rewards, and the `/inventory` command; began extracting economy logic into dedicated helpers.
- **Inter-Chat Connect & Moderation Hardening (Jun – Nov 2024):** Added interactive Inter-Chat Connect panels with channel option dropdowns, support for existing channels, anti-invite/profanity/file filtering, private deletion commands, and a dedicated channel listener (`listeners/channels.js`).
- **Modular Listener Split (Feb 2024):** Separated bot event handling into dedicated worker listeners (`guilds.js`, `interactions.js`, `messages.js`, `ready.js`) and controllers (`commands.js`, `filters.js`, `mailer.js`, `server.js`) on `discord.js v14.18` + `MongoDB` + `Express`.

## [v9.1 — ZOTB Companion] - 2022 to 2025
- **`ZOTB_9.1` (ZiBO On The Beat):** Dedicated standalone music bot (`discord.js v14`, `@discordjs/voice`, `@distube/ytdl-core`, `yt-search`, `ffmpeg`) spun off to isolate voice playback from the core community bot.

## [v8.3A / v8.3B] - 2022-05 to 2022-11
- **Discord.js v14 & MongoDB Migration (`ZiBO_8.3A`):** Upgraded to `discord.js v14.0`, introduced `mongodb` persistence, `discord-modals`, and began migrating legacy prefix commands to native Discord Slash Commands (`/say`, `/help`, `/profile`, `/invite`, `/support`, `/feedback`) alongside the initial Git repository setup (`Oct 2022`).
- **Multi-Shard Exploration (`ZiBO_8.3B`):** Tested multi-shard architecture (`index_shard1.js`, `index_shard2.js`, `operator.js`) while running the modular bot suite (`iArcadia`, `iCommunity`, `iMusic`, `iSmart`).

## [v6.4 – v7.1] - 2022-01 to 2022-07
- **Voice & Interaction Upgrade:** Upgraded to `discord.js v13.6` with `@discordjs/voice` and a custom interaction handler (`PFXInteract.cjs`), continuing the split-module architecture (`iArcadia`, `iCommunity`, `iMusic`, `iSmart`) backed by MySQL and Canvas image generation.

## [v5.1] - 2021-08 to 2021-12
- **Discord.js v13 & Multi-Module Architecture (`ZiBO_5.1_DJS12`):** Transitioned toward `discord.js v13.4` and split bot responsibilities into four thematic modules: `iArcadia` (games/fun), `iCommunity` (community/moderation), `iMusic` (ZiBO On The Beat), and `iSmart` (ZiBO Smart Bot).

## [v3.0] - 2021-04 to 2021-07
- **Feature Expansion:** Expanded `discord.js v12` bot with Canvas image generation, Top.gg SDK integration, anti-spam protection, reaction roles, poll embeds, YouTube audio streaming (`ytdl-core`, `ffmpeg`), anime/GIF APIs, and local/SQLite/MySQL storage (`lowdb`, `better-sqlite3`, `mysql`).

## [v0.1 – v2.1] - 2019 to 2021-04 (Genesis)
- **Early Prototypes (`ZiBO_0.1`, `ZiBO_0.3`, `ZiBO_2.1`):** Initiated in 2019 as a personal French community Discord bot built in JavaScript on `discord.js v12`, introducing the first command & event loaders (`clear`, `help`, `infos`, `ping`, `server`, `ready`, `message`).
