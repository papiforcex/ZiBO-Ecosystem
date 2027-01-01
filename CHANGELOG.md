# Changelog

All notable changes to the **ZiBO Ecosystem** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and starting with **ZiBO V2**, this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) (`vMAJOR.MINOR.PATCH`).

---

# ZiBO V2 (`v2.0.0` → `v2.10.0` • Dec 2025 – Present)

## [2.10.0] - 2027-01-01

### Added

- **Private Inter-Chat Reactions Sync (`Discord ↔ Fluxer`):** Opt-in reaction mirroring for Unicode and supported ZiBO custom emojis across linked Private Network channels and threads.
- **Private Inter-Chat Threads, Forums & Media Channel Mirroring:** Opt-in mirroring for threads, forum posts, and media channels across linked Private Networks, including matching tags, replies, edits, deletes, reactions, and thread status updates (rename, archive, lock, and delete).
- **Dashboard Sync Toggles:** Added **Sync Reactions** and **Sync Threads & Forums** switches to Private Network settings (`EN`, `FR`, `ES`).
- **Compatible Channel Types Showcase:** Added a visual overview of supported channel types (`Text`, `Announcements`, `Threads`, `Forums`, and `Media`) with color-coded Public and Private badges, alongside updated comparison table entries for **Reactions sync** and **Threads & forums sync**.

### Changed

- **Optional Target Channel on `/interchat setup` & `/interchat join`:** You can now specify a target channel directly on Discord and Fluxer to link Forum or Media channels from any text channel.
- **Cleaner Feature Pages:** Removed redundant demo hints and teaser banners from the Inter-Chat and ZiBO BanK feature pages.

### Fixed

- **Thread Edit, Delete & Reaction Reliability:** Fixed message edits, deletes, and reactions inside mirrored threads and forum posts so updates stay in sync reliably across platforms.

---

## [2.9.0] - 2026-12-31

### Added

- **Public vs. Private Inter-Chat Comparison & Admin FAQ:** Added a clear side-by-side comparison table and a collapsible Admin FAQ covering bot filtering, edit/delete sync, silent Private Networks, optional economy/reputation, and zero chat-log archival.
- **In-Dashboard Minecraft Account Linking:** Added a dedicated Minecraft linking modal on **Linked Accounts & Sync** (synced with the **Overview** workspace) alongside improved **ZiBO Craft** economy syncing.
- **External Platform Status Strip:** Added live status indicators for **Discord** and **Fluxer** on the Status page and renamed uptime badges to **Last restart** for clearer deployment visibility.

### Changed

- **Public Inter-Chat Clarification & Unified Setup/Leave Commands:** Renamed user-facing "Global Inter-Chat" labels to **Public Inter-Chat** across the web app, bot, and legal documentation; merged `/interchat create` into `/interchat setup` (`public` or `private`, with a backward-compatible `&interchat create` alias); and renamed `/interchat unlink` to **`/interchat leave`** (FR: `quitter`, ES: `salir`, with an owner reminder when leaving a Private Network).
- **Scheduled Inter-Chat Quizzes Disabled by Default:** Scheduled Public Inter-Chat quizzes are now turned off by default until future per-server toggles are introduced.

### Fixed

- **Sharp HD `/card` E-Card Backgrounds:** Upgraded background image resolution to eliminate blurry rendered E-Card backgrounds.
- **Fluxer & Database Reliability:** Improved Fluxer status handling and economy profile database reliability.

---

## [2.8.2] - 2026-12-29

### Fixed

- **Featured Communities & Minecraft Commands:** Fixed Discord `/community setup` and `/community edit` modal validation errors, improved Fluxer `&community confirm` invite verification, fixed the `/minecraft link` account verification flow, and corrected third-person activity text on `/minecraft profile`.
- **Fluxer Parity & Reliability:** Fixed the `&link` feature banner display, added automatic Components V2 fallback rendering on Fluxer, fixed Private Bridge edit synchronization for fallback messages, localized dates across economy and profile commands, added Spanish Fluxer command aliases, and improved gateway reconnection resilience.

### Improved

- **Complete Trilingual Localization (`EN` / `FR` / `ES`):** Finished full translation coverage across all commands, modals, interactive buttons, and localized number formatting—honoring personal and server `/lang` preferences everywhere.
- **Economy, Shop & Inter-Chat Safeguards:** Hardened server shop role hierarchy and price bounds, strengthened economy transaction and cooldown integrity, aligned subscription tier precedence across Discord and web plans, and added stronger Inter-Chat anti-impersonation and report cooldown protections.
- **Official Announcements & Visual Polish:** Upgraded Official Announcement confirmation previews with multi-part auto-splitting and standardized embed layouts across Discord and Fluxer.

---

## [2.8.0] - 2026-12-27

### Added

- **Curated Feeds & Alerts (`Accelerate`, Discord & Fluxer):** Automated server-side alerts for Free Games (GamerPower), paid PC Game Deals (CheapShark with automatic Steam descriptions, genres, studios, release dates, and wide banners), YouTube uploads (native playable video embeds), and Twitch-ready live alerts. Supports single-channel Discord/Fluxer delivery with optional role pings, Private Bridge fan-out (Lite/Premium), direct Steam/Epic desktop launcher buttons with browser fallbacks, and anonymous click counters surfaced on the homepage telemetry.
- **GDPR Self-Service Data Export:** Download a complete `.json` archive and standalone dark-mode `.html` report directly from the Account & Privacy modal (via the sidebar profile card or Linked Accounts), with a 24-hour cooldown and optional copy delivered to your verified email.
- **Scoped & Timed Inter-Chat Bans:** `/icban add` now defaults to Global Inter-Chat only (keeping Private Bridges isolated), adds optional ban durations (`duration_hours`), and introduces `/icban list` for viewing active bans and expirations.

### Changed

- **Redesigned Homepage Hero & Modular Sections:** Anchored a reactive curved SVG-masked hero showcase with a live typewriter code backdrop, tilted phone preview, balanced `100svh` mobile layout, and permanent frosted header depth; extracted homepage blocks into dedicated section modules.
- **Dashboard Component & Layout Polish:** Unified dashboard modals and custom obsidian dropdown selects, consolidated design tokens into a single source of truth, restored full-width Inter-Chat bridge cards with full setting descriptions, and added quick module shortcuts on Notifications & Broadcasts.

### Fixed

- Resolved a production CSS minification quirk that dropped standard `backdrop-filter` / `filter` rules (restoring glassmorphism blur and ambient glows in Firefox), prevented free giveaways from duplicating inside Game Deals feeds, fixed non-Steam portrait cover images and 3-column field wrapping on deal embeds, shortened the French Billing sidebar label to prevent truncation, and formatted discount badges cleanly (`-50%+`).

---

## [2.7.0] - 2026-12-26

### Added

- **Discord Components V2 (Wave 1):** Upgraded `/help`, `/commands`, `/stats`, and `/vote` on Discord with modern Containers, Sections, and instant client-side collapsible drawers (powered by `discord.js@14.29.0`), while keeping full Fluxer compatibility.
- **Accelerate Live Activity & Cashflow Telemetry:** Added live Daily Missions progress, Terminal Breaker career metrics, quick Notification toggles, a 7-day ZiBO BanK Cashflow chart, and a scrollable Transactions & Inventory ledger directly in the dashboard.

### Changed

- **Accelerate Bento Dashboard Overhaul:** Rebuilt all 6 dashboard workspaces (`Overview`, `ZiBO BanK`, `Linked Accounts`, `Billing & Plan`, `Inter-Chat Networks`, and `Server Management`) into a unified full-width obsidian Bento layout with a foldable sticky icon rail, shared semantic design tokens, enriched subscription & refund transparency cards, and streamlined single-bar server switching.

### Fixed

- Differentiated Global Inter-Chat vs. Private Bridge badges on the Server Management Inter-Chat tab, resolved right-edge clipping of the 16-digit E-Card number, and prevented sidebar label truncation on expanded desktop layouts.

---

## [2.6.0] - 2026-12-25

### Added

- **Inter-Chat V3.1:** Cross-platform reply quoting (`Discord ↔ Fluxer`, with clickable jump links on Private Bridges), automatic Edit & Delete synchronization on Private Bridges, optional embed/webhook forwarding, Clean Mirror mode, and per-bridge settings toggles in the Accelerate Dashboard.
- **Web Subscriptions via Polar:** Monthly & Annual **ZiBO Lite** and **ZiBO Premium** web checkout with self-service Customer Portal management and an updated Refund Policy.
- **Accelerate Dashboard Banking:** Live Wallet ↔ Bank Deposit & Withdraw transfers directly from the dashboard alongside your real equipped ZiBO E-Card.

### Changed

- **Accelerate Redesign & Polish:** Modernized homepage hero with live Discord mobile preview over a ZiBO V2 code backdrop, equal-height feature cards, glass-blur styling, streamlined navigation header, and sanitized public `/status` telemetry.
- **Privacy & Automatic Data Retention:** Expanded Privacy Policy with transparent retention windows (automatic session & platform cache expiration, zero OAuth tokens stored at rest, and 7-day anonymous Private Bridge sync IDs with zero raw message archival) plus official Fluxer CDN avatar rendering.

### Fixed

- Resolved Dashboard E-Card balance coordinate overlaps, chained reply quote nesting, cross-platform display name formatting, and Fluxer-only notification preference persistence.

---

## [2.5.0] - 2026-12-24

### Added

- **Featured Communities Directory (`zibobot.com/communities`):** Launched the public SFW community showcase uniting **Discord**, **Fluxer**, and **Discord × Fluxer Bridged** servers—complete with an interactive 3D-tilt Top 3 Spotlight podium, live search, platform/category/language filters, detailed server modals, and community reporting.
- **Cross-Platform `/community`, `/bump` & `&bump` Engine:** Server administrators can opt in and manage their directory listing via `/community` (`&community`) or directly from the **Accelerate Dashboard**, while members can bump listed servers every 2 hours with `/bump` (`&bump`) to earn **1,500 ZC** (scaled by subscription tier).
- **ZiBO Embedded Hub (Discord Activity):** Launching ZiBO as a Discord Activity outside an active Voice match now opens a sleek circular-orb **ZiBO Hub** featuring **Terminal Breaker**, **Accelerate Dashboard**, **ZiBO Portal**, and **Docs**, with native Discord external link handoff, Discord Rich Presence updates, smart Voice channel routing, late-joiner spectating, and an upgraded **ZiBO BanK & E-Card** wallet popup.
- **Adaptive Reputation-Driven Inter-Chat Shield:** Upgraded Global Inter-Chat content moderation to a smart 2-tier pipeline—gently censoring everyday profanity for healthy users while automatically escalating repeat offenders and low-reputation accounts, keeping Private Bridges unencumbered and private.
- **Per-Server Localized Inter-Chat Quizzes & Broadcasts:** Inter-Chat quizzes, maintenance notices, and server-join announcements now automatically adapt to each connected server's preferred language (`EN`, `FR`, `ES`), accepting multilingual answers.

### Changed

- **Terminal Breaker Theme System Overhaul:** Set **Stealth Obsidian** as the default theme, organized themes into clear categories (Dark & Light, Gradients, Classic Accents), added a new signature gradient theme, and bound button fills, background sunset horizons, and floating particles to update live with every theme switch.
- **Accelerate Header & Legal Transparency (`zibobot.com`):** Streamlined navigation bar ergonomics for the new Communities directory and updated the Privacy Policy and Terms of Service for Featured Communities listing consent and moderation clarity.
- **Full Internationalization (`EN` / `FR` / `ES`) & Platform-Ready Core:** Completed a full localization pass across bot commands, notices, and vote notifications, refreshed global bot presence messages, and modularized internal platform adapters to prepare for future chat platforms.
- **Ecosystem-Wide Security & Reliability Hardening:** Strengthened economy balance operations, cooldown claims, guild administration checks, multiplayer match verification, API rate limiting, and zero-vulnerability dependency hygiene across the API and Bot.

### Fixed

- **Polar Cryo Light Theme Visibility:** Resolved high-contrast visibility and overlay issues in Terminal Breaker's Polar Cryo theme and removed redundant pulsing status dots across lobby and menu pills.
- **Inter-Chat False Positives:** Eliminated overly aggressive strict-mode filtering on ordinary messages while improving resilience against obfuscated spam and phishing links.
- **Wallet Modal Sync State:** Fixed an infinite sync indicator inside the Terminal Breaker Wallet modal when displaying E-Card details and linked platform badges.

---

## [2.4.0] - 2026-12-16

### Added

- **Multi-Platform Status Telemetry (`zibobot.com/status`):** Added dedicated **ZiBO Fluxer Bot (Fluxer Gateway)** health monitoring and 60-day rolling uptime history alongside Discord Gateway telemetry, plus live Discord vs. Fluxer channel breakdowns and private network counts for **Inter-Chat V3**.
- **Multi-Platform `/stats` & `&stats` Breakdown:** Upgraded technical and Inter-Chat statistics commands across Discord and Fluxer to display combined and per-platform server, user, latency, connected channel, private network, and message counts.
- **Private Inter-Chat V3 Network Management API:** Shipped authenticated REST endpoints for listing owned and joined private networks (with owner-only pairing codes and active tier quotas), rotating pairing codes (`IC-XXXXXX`), unlinking channels, and disbanding private networks with live cache synchronization.
- **Public `/changelog` Page (`zibobot.com/changelog`):** Launched a live release history page synced directly with the ecosystem changelog, featuring structured version badges, categorized release notes, and a collapsible Generation 1 archive.

### Changed

- **Multi-Platform Global Telemetry:** Extended ecosystem statistics payloads with dedicated Discord and Fluxer server, user, Inter-Chat channel, linked account, and private network counters.
- **ZiBO Accelerate Visual Polish (`zibobot.com`):** Introduced unified top-accent macOS window frames with Discord dark surfaces across feature previews, a 2-row Hero CTA grid with Discord & Fluxer platform icons, a streamlined viewport-centered header with a grouped **Resources** menu, scrollable command cards on `/commands`, and an active creator link in the footer.

---

## [2.3.0] - 2026-12-16

### Added

- **Inter-Chat V3 — Cross-Platform Global Network:** Expanded the Global Inter-Chat relay natively across **Discord** and **Fluxer**, enabling seamless real-time messaging and attachment sharing between communities on both platforms.
- **Private Inter-Chat Networks & Discord ↔ Fluxer Bridges:** Introduced private, invite-code-secured networks (`IC-XXXXXX`) allowing communities to pair specific Discord and Fluxer channels into dedicated bridges or multi-server hubs with tiered slot quotas (`Free`: 1 network / 2 channels, `Lite`: 3 networks / 5 channels, `Premium`: 10 networks / 15 channels).
- **Unified `/interchat` & `&interchat` Management Suite:** Added `create`, `join`, `info`, `rotate-code`, and `kick` subcommands alongside full cross-platform parity for `setup`, `unlink`, `profile`, `ranking`, `report`, and `panel`.
- **Smart Cross-Platform Display Names & Bidirectional Emoji Translation:** Relayed messages automatically format sender attribution across platforms (including linked Discord ↔ Fluxer identities) and translate ZiBO custom emojis in both directions.
- **Cross-Platform Consent Notices & Pairing Code Privacy:** Newly connected channels automatically receive a clear transparency notice detailing real-time off-platform relaying and transient in-memory processing, while private pairing codes are delivered privately (ephemerally on Discord and via direct message on Fluxer).
- **Fluxer Bot List (`fbl.gg`) Integration:** Added automated Fluxer server count reporting, startup command catalog synchronization, verified vote webhook rewards (`ZC` + consecutive vote streaks credited to canonical linked profiles), and dual-platform voting links in `/vote` & `&vote`.
- **Direct Fluxer Bot Invites on ZiBO Accelerate:** Added localized (`FR`, `EN`, `ES`) **Add to Fluxer** invite actions alongside **Add to Discord** across `zibobot.com`.

### Changed

- **Plain-Text Fluxer Webhook Parity & Canonical Channel Naming:** Upgraded Fluxer Inter-Chat delivery to match Discord's clean plain-text webhook layout (with compact embeds reserved strictly as a fallback) and standardized bot-managed channel names across both platforms to `「{emoji}」{channel-name}` (e.g., `「🌍」inter-chat` and `「🔒」{network-name}`).
- **Canonical Cross-Platform Identity & Security:** Inter-Chat moderation bans, content filtering (anti-phishing, invite blocking, spam cooldowns), and activity statistics now resolve against unified canonical accounts across Discord and Fluxer.
- **Embed Field Consistency:** Standardized embed field titles across Discord and Fluxer commands to ZiBO's unified icon-and-underline style.
- **Legal Documentation Update (`zibobot.com`):** Updated Legal Notice, Terms of Service, Privacy Policy, and Subscriptions terms to reflect registered publisher status, **Fluxer** platform coverage, `ZC` virtual currency, Inter-Chat V3 tier quotas, and transient in-memory cross-platform relay disclosures.

---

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

- **Fluxer Platform Integration:** Integrated Fluxer core support into the ZiBO bot engine, bringing ZiBO natively to the Fluxer platform alongside Discord.
- **Unified CommandContext Architecture:** Refactored core commands (economy, general, Inter-Chat, Minecraft, and admin) onto a unified cross-platform command context abstraction with a dedicated Fluxer payload sanitizer.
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
  - Rebuilt with strict TypeScript typing and a dependency-injected service container architecture.
  - **Full Localization (`FR`, `EN`, `ES`):** Localized all commands, services, events, and utilities.
  - **ZiBO BanK & Economy V2:** Atomic balance operations, immutable transaction ledger, HD customizable virtual E-Cards (`/card`), peer-to-peer transfers, daily rewards, daily quests, inventory, and custom server shops with automated tax/revenue sharing.
  - **Inter-Chat Network V2:** Real-time webhook-powered cross-server chat with anti-phishing and content filtering, custom Inter-Chat display names and avatars, global moderation bans with autocomplete, maintenance toggles, and scheduled daily Inter-Chat quizzes.
  - **Discord App Store Subscriptions:** Native Lite (`2x` earnings, customization & shop discounts) and Premium (`4x` earnings, unlimited free customization, up to `-65%` E-Shop discounts) entitlement handling.
  - **Top.gg Voting System:** Automated vote webhook rewards with consecutive vote streak bonuses and deduplicated notifications.
  - **ZiBO Craft Integration:** Slash commands for Minecraft server status, player profiles, and account linking.
  - **User-Installable Commands:** Expanded command accessibility to Discord user-installable contexts.
- **ZiBO Connect API V2:** Strict n-tier Domain-Driven Design gateway (Routes, Middlewares, Controllers, Services, and Data Layer), unified database topology eliminating V1 split-brain inconsistencies, stateless JWT authentication, dual Discord OAuth2 strategies, and real-time Socket.io gameplay rooms.
- **ZiBO Accelerate (`zibobot.com`):** New Vue 3 + Vite + Pinia web portal featuring the public showcase, command explorer, and live server/economy administration dashboard.
- **Terminal Breaker (`breaker.papiforcex.com`):** Launched the cyberpunk multiplayer arcade game for both web browsers and Discord Voice Activities.

---

# Generation 1 Archive (`v0.1` → `v9.1` • 2019 – 2025)

> **Why is this section marked "Legacy / Generation 1"?**
>
> Between **December 2019** and **October 2022**, ZiBO was developed and backed up strictly locally without Git or a formal Semantic Versioning system — which is why early builds (`v0.1`–`v8.3`) are reconstructed from preserved local archives rather than commit history. Structured Git version control on GitHub began in **October 2022** (matching [Chapter 04 of Our Story](https://zibobot.com/story)).
>
> Similarly, ZiBO's web presence originally lived under its creator's personal domain (`papiforcex.com/zibo`, registered in 2021) and then `zibo.papiforcex.com` before moving to the standalone `zibobot.com` domain in **July 2024**. Active Semantic Versioning (`v2.x.y`) began with the ground-up TypeScript V2 rewrite on **December 31, 2025**.

## [v9.1] - 2023-05 to 2025-09 (Final Generation 1 Era)

- **ZiBO Craft Arrival & Music Retirement (May 2025):** Integrated **ZiBO Craft** Minecraft survival commands and in-game ZiBO BanK stats synchronization; permanently retired the legacy music playback feature from the main bot.
- **ZiBO NGX & Early Accelerate Hub (Mar – Nov 2025):** Launched the **ZiBO NGX** desktop companion (Discord Rich Presence, Steam game detection, in-game overlay, shared Notes) and the first standalone **Accelerate** web hub uniting ZiBO Bot, ZiBO NGX, ZiBO Craft, and web AI chat.
- **Guild E-Shop & Inventory System (Mar 2025):** Introduced customizable server shops with custom banners, automated Discord role assignments on purchase, and the `/inventory` command backed by a dedicated economy service layer.
- **First Official Website, GitBook Docs & Discord App SKUs (Jun – Nov 2024):** Launched the first standalone showcase site (`zibo.papiforcex.com`), official community documentation (`docs.zibobot.com`), Discord App Store SKUs, customizable HD **ZiBO E-Card** skins, vote rewards, and interactive **Inter-Chat Connect** panels with channel dropdown selectors and anti-phishing / anti-invite moderation.
- **Modular Architecture Split (Feb 2024):** Refactored the long-running single-file bot into dedicated event listeners, feature helpers, content filters, and an internal telemetry server.
- **Inter-Chat V2, ZiBO Connect Web & Real AI (May – Oct 2023):** Shipped the major **Inter-Chat V2** overhaul (May 2023), launched **ZiBO Connect** web management for Notes, **ZiBO BanK**, and **E-Shop** (May – Aug 2023), introduced GPT-powered AI commands & the **"El Chato"** web chat assistant (May – Oct 2023), and began migrating prefix commands systematically to Discord Slash Commands.

---

## [ZOTB] - 2022 to 2025 (ZiBO On The Beat Companion)

- **Dedicated Music Companion:** Spun off **ZOTB (*ZiBO On The Beat*)** as an independent standalone voice and music bot on Discord.js v14, carrying on voice audio streaming and queue controls separately from the core community bot.

---

## [v8.3] - 2022-05 to 2022-11

- **Discord.js v14 & Cloud Database Migration:** Upgraded the bot platform to Discord.js v14, transitioned persistence toward MongoDB cloud storage, introduced interactive modal dialogs and mini-games (`Chance`, `Tic-Tac-Toe`, `Heads or Tails`), and debuted Canvas-rendered user profile banners alongside the first native Slash Commands.
- **Multi-Shard Exploration:** Explored dual-worker sharding and early E-Card / VIP foundations to prepare the community bot for larger server scale.

---

## [v6.4 – v7.1] - 2022-02 to 2022-07

- **Post-Shutdown Rebuild & Proto-Localization:** Following the unexpected takedown of the original public bot in early 2022, rebuilt ZiBO from the ground up on Discord.js v13.6—extracting text, commands, events, and embeds into structured external language data files as ZiBO's earliest localization foundation.
- **Playful Rule-Based Chatbot:** Introduced a custom pattern-matching conversational assistant featuring natural-language command matching and escalating witty replies when repeatedly pinged.

---

## [v5.1] - 2021-10 to 2021-12

- **Four-Bot Fleet Split:** Transitioned to Discord.js v13 and split responsibilities across four specialized companions—**ZiBO XS** (core utility & social), **ZOTB** (*ZiBO On The Beat* music), **Arcadia** (games & entertainment), and **Community** (server tooling & automation).
- **Birth of Inter-Chat & ZiBO BanK:** Shipped the very first version of **Inter-Chat** (real-time cross-server chat) alongside the debut of **ZiBO BanK** (message-driven economy with wallet cards, bank savings, and early custom card skins).

---

## [v3.0] - 2021-04 to 2021-07

- **First Public Boom & Top.gg Launch:** Expanded rapidly with YouTube voice music streaming during Discord's golden music-bot era, live COVID-19 statistics trackers, dynamically generated Canvas images, reaction roles, polls, anti-spam protection, ZiBO's first database integration, and its first public Top.gg launch.

---

## [v2.1] - 2020-10 to 2021-02

- **Revival (*PFX ZiBO 2.0*):** Relaunched in October 2020 after an initial pause with a full suite of classic server moderation, utility, anime, meme, and entertainment commands, plus early real-time info trackers and mini-game experiments.

---

## [v0.1 – v0.3] - 2019-12 to 2020-10 (Genesis)

- **The First 60-Line Prototype:** Created in December 2019 as **PFX ZiBO**, a personal French community Discord bot starting from roughly 60 lines of JavaScript, introducing the very first core utility commands (`ping`, `help`, `infos`, `server`, `clear`) and early modular command/event loaders.
