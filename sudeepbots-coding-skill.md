---
name: @SUDEEPBOTS-coding-skill
description: "GitHub profile skill from @SUDEEPBOTS. Use it when the task would benefit from mimicking this developer's repo choices, coding style, and implementation techniques."
---

## What they tend to build

- Telegram-first products: music bots, waifu/collection bots, automation bots, and bot-backed APIs.
- Features are usually **interactive and stateful**: queues, playlists, trade flows, battle systems, stats, search, spawn logic.
- They like projects that are both a bot and a service layer: bot commands on top of FastAPI/MongoDB-backed APIs.
- The tone is “ship something usable now”: deployment-ready, uptime-focused, and built for VPS/Heroku/Render-style hosting.
- Core goals are usually **speed, low latency, and reliability**, especially for streaming and bot responsiveness.

## Coding patterns to mirror

- Prefer **small feature modules** over large monolith files. Repos suggest a layout like `modules/`, `utils/`, `database/`, and feature-specific handlers.
- Keep Telegram command logic separate from shared helpers and persistence code.
- Use **async-friendly IO** patterns for bot actions, API calls, and database access.
- Expose simple helper utilities for repeated bot concerns like command parsing, prefix handling, and callback/query helpers.
- Make configuration explicit through `config.py` or environment variables; the repos consistently assume deploy-time config.
- Include operational code by default: logging, health/ping, stats, broadcast/admin commands, and startup scripts.
- Favor concrete, production-minded naming over abstract architecture. The codebase style is pragmatic, not framework-heavy.

## Product and UI taste

- The public-facing style is highly visual and promotional: emojis, badges, centered sections, animated README elements, and bright stat cards.
- Descriptions lean on words like **advanced**, **high-performance**, **zero-latency**, **premium**, and **fast**.
- Feature lists are usually crisp and benefit-driven rather than technical essays.
- Good UI in this ecosystem should feel:
  - dark-themed or neon-accented
  - bot-centric and chat-friendly
  - concise, status-oriented, and deployment-ready
- For bot UX, mirror the preference for:
  - inline actions and callbacks
  - clear status/ping outputs
  - obvious command flows
  - minimal friction for group use

## Tech stack clues

- Primary language: **Python**
- Common bot framework: **Pyrogram**
- Common API framework: **FastAPI**
- Frequent persistence: **MongoDB**, with **Redis** for caching/state
- Media/streaming stack: **FFmpeg**
- Deployment/runtime tools: **Docker**, `Procfile`, `runtime.txt`, `start` scripts, Heroku/Render/Railway-style configs
- Adjacent tooling appears too: Node.js/JavaScript, TypeScript, Kotlin, Java, PHP — but the center of gravity is Python bot/backend work
- Linux/VPS deployment is a strong assumption; code often expects shell scripts and process-based startup

## When to inspect repos first

- Before adding a new feature, inspect the repo if it touches:
  - bot command routing
  - callback/query handling
  - database schemas or collection names
  - startup scripts or deployment files
  - streaming/download logic
- Check the existing module structure first; naming and layout are feature-driven and can vary between repos.
- Inspect before refactoring because some repos include **generated/readme-driven artifacts**, multiple entrypoints, or platform-specific deployment files.
- If the task involves media streaming, bot session handling, or API integration, read the current implementation first — these projects often have custom performance or anti-abuse logic already baked in.
- Also inspect first when working across languages, since one repo may contain a Python bot plus a small Node helper or auxiliary service.

## Repo Map

- [SUDEEPBOTS/YUKIYTAPI](https://github.com/SUDEEPBOTS/YUKIYTAPI): ⚡ ᴀ ʜɪɢʜ-ᴘᴇʀꜰᴏʀᴍᴀɴᴄᴇ, ᴢᴇʀᴏ-ʟᴀᴛᴇɴᴄʏ ʏᴏᴜᴛᴜʙᴇ ꜱᴛʀᴇᴀᴍɪɴɢ & ᴅᴏᴡɴʟᴏᴀᴅɪɴɢ ᴀᴘɪ ᴡɪᴛʜ ᴊꜱ ᴄʜᴀʟʟᴇɴɢᴇ ʙʏᴘᴀꜱꜱ ⚡ (5 stars, Python, topics: fastapi, music-bot, music-bot-telegram, python3)
- [SUDEEPBOTS/ANIYAXMUSIC](https://github.com/SUDEEPBOTS/ANIYAXMUSIC): ⚡ ᴀ ʜɪɢʜ-ᴘᴇʀꜰᴏʀᴍᴀɴᴄᴇ, ᴢᴇʀᴏ-ʟᴀᴛᴇɴᴄʏ ʏᴏᴜᴛᴜʙᴇ ꜱᴛʀᴇᴀᴍɪɴɢ & ᴅᴏᴡɴʟᴏᴀᴅɪɴɢ music bot ᴡɪᴛʜ ᴊꜱ ᴄʜᴀʟʟᴇɴɢᴇ ʙʏᴘᴀꜱꜱ ⚡ (3 stars, Python, topics: hellfiredevs, music-bot, music-bot-telegram, protected-branches-true)
- [SUDEEPBOTS/SHANJU110](https://github.com/SUDEEPBOTS/SHANJU110) (0 stars, Python)
- [SUDEEPBOTS/SIMMY-X-MUSIC-](https://github.com/SUDEEPBOTS/SIMMY-X-MUSIC-): 🎵 ꜱɪᴍᴍʏ x ᴍᴜꜱɪᴄ - ᴀɴ ᴀᴅᴠᴀɴᴄᴇᴅ, ꜰᴀꜱᴛ, ᴀɴᴅ ᴘᴏᴡᴇʀꜰᴜʟ ᴛᴇʟᴇɢʀᴀᴍ ᴠᴏɪᴄᴇ ᴄʜᴀᴛ ᴍᴜꜱɪᴄ ʙᴏᴛ ᴡʀɪᴛᴛᴇɴ ɪɴ ᴘʏᴛʜᴏɴ. ꜱᴜᴘᴘᴏʀᴛꜱ ꜱᴇᴀᴍʟᴇꜱꜱ ꜱᴛʀᴇᴀᴍɪɴɢ ᴠɪᴀ ᴘʏᴛɢᴄᴀʟʟꜱ! 🚀 (2 stars, Python, topics: music-bot, music-bot-telegram, pyrogram, pytgcalls)
- [SUDEEPBOTS/SONYMUSIC](https://github.com/SUDEEPBOTS/SONYMUSIC) (0 stars, Python)
- [SUDEEPBOTS/YUKIWAFUS](https://github.com/SUDEEPBOTS/YUKIWAFUS): 🌸 Premium Telegram waifu collection bot — guess, collect, trade & battle your waifus! (1 stars, Python, topics: anime, apis, mongodb, pyrogram)
- [SUDEEPBOTS/SUDEEPBOTS](https://github.com/SUDEEPBOTS/SUDEEPBOTS): Config files for my GitHub profile. (8 stars, topics: config, github-config)
- [SUDEEPBOTS/Eco-](https://github.com/SUDEEPBOTS/Eco-) (4 stars, Java)
- [SUDEEPBOTS/YUKIHOSTT](https://github.com/SUDEEPBOTS/YUKIHOSTT): Yukihost (4 stars, Kotlin)
- [SUDEEPBOTS/UIO-APP](https://github.com/SUDEEPBOTS/UIO-APP): Uio-app an open source (4 stars, Kotlin)
- [SUDEEPBOTS/WEATHER](https://github.com/SUDEEPBOTS/WEATHER) (4 stars, TypeScript)
- [SUDEEPBOTS/Barthdaywish](https://github.com/SUDEEPBOTS/Barthdaywish) (4 stars, HTML)
- [SUDEEPBOTS/YUKIHOST](https://github.com/SUDEEPBOTS/YUKIHOST) (4 stars, PHP)
- [SUDEEPBOTS/SUDEEPGRAMS](https://github.com/SUDEEPBOTS/SUDEEPGRAMS) (4 stars, Python)
- [SUDEEPBOTS/Cutiegram](https://github.com/SUDEEPBOTS/Cutiegram) (3 stars, Java)
- [SUDEEPBOTS/pytgcalls](https://github.com/SUDEEPBOTS/pytgcalls) (3 stars, Python)
- [SUDEEPBOTS/WAFUDATABASE](https://github.com/SUDEEPBOTS/WAFUDATABASE): 🌸 Secure Waifu Database API — 6000+ waifus | Built with FastAPI + MongoDB | Random, Search, Add & more (3 stars, topics: anime, api, api-rest, bot-api)

## How To Use This Skill

- Reach for this skill when the user asks for 𝐒𝐔𝐃𝐄𝐄𝐏𝐁𝐎𝐓𝐒's style, when the repo stack matches this person's ecosystem, or when studying their real code would reduce made-up output.
- Pick one or more relevant repositories from the list above based on the current task.
- Clone the most relevant repository or repositories into `/tmp` for temporary inspection.
- Study the implementation details, naming patterns, architecture, UI taste, and tooling choices there.
- Return to the main task and apply the useful patterns you observed instead of copying blindly.
- Treat the upstream repositories as reference material for style and technique, then adapt them to the current codebase responsibly.
