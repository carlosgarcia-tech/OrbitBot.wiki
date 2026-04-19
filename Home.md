# VaniaBot

A production-grade WhatsApp bot built with TypeScript and Baileys, featuring multi-instance architecture, AI integration, and robust moderation tools.

---

## Features

- **AI Integration**: Groq-powered chat with LLaMA 3, Whisper transcription
- **Moderation**: Ban, kick, mute, warn, anti-spam, anti-link
- **Economy**: Daily rewards, work, casino, shop, bank
- **Media**: YouTube, TikTok, Instagram downloads, stickers
- **Multi-Instance**: Up to 50 SubBots via Orchestrator
- **Database**: SQLite (primary) with MongoDB backup

---

## Architecture Highlights

### Circuit Breaker Pattern

AI provider fallback that prevents cascade failures:

```
Groq (primary) → Gemini (backup) → Ollama (local) → Keywords
```

### Multi-Instance Orchestrator

- Health checks every 60 seconds
- Auto-recovery within 10 seconds
- Process isolation
- Encrypted session storage

### Database Migrations

22+ SQLite migration versions for safe schema evolution.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Runtime | Node.js 20+ |
| Language | TypeScript 5 |
| WhatsApp | Baileys v7 |
| AI | Groq SDK |
| Database | SQLite / MongoDB |
| Cache | Redis / In-Memory |

---

## Quick Start

1. [Installation](./Installation) - Install VaniaBot
2. [Configuration](./Configuration) - Configure .env
3. Run the bot
4. Use `.help` to see commands

---

## Documentation

### Getting Started
- [Installation](./Installation)
- [Configuration](./Configuration)

### Architecture
- [Architecture Overview](./Architecture-Overview)
- [Core](./Core)
- [Middlewares](./Middlewares)
- [Orchestrator](./Orchestrator)
- [Repositories](./Repositories)

### Services
- [Database Services](./Database-Services)
- [External Services](./External-Services)
- [Download Services](./Download-Services)
- [Moderation Services](./Moderation-Services)
- [Permission Services](./Permission-Services)
- [SubBot Services](./SubBot-Services)
- [System Services](./System-Services)
- [Game Services](./Game-Services)

### Commands
- [Admin Commands](./Admin-Commands)
- [Economy Commands](./Economy-Commands)
- [Media Commands](./Media-Commands)
- [Utility Commands](./Utility-Commands)
- [Owner Commands](./Owner-Commands)

### Guides
- [Troubleshooting](./Troubleshooting)

---

## Stats

| Category | Count |
|----------|-------|
| Total Commands | 375 |
| Services | 124 |
| Middlewares | 16 |
| Max SubBots | 50 |

---

## Need Help?

- [Troubleshooting Guide](./Troubleshooting)
- [GitHub Issues](https://github.com/CARLOSGRCIAGRCIA/VaniaBot/issues)