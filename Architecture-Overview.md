# Architecture Overview

VaniaBot is built with a modular, layered architecture designed for reliability, scalability, and maintainability.

## High-Level Architecture

```mermaid
flowchart TD
    WhatsApp["WhatsApp Network<br/>(Baileys v7 Client)"]

    WhatsApp --> Core

    subgraph Core ["Application Core"]
        direction TB
        Client["Client.ts<br/>Handles message processing & events"]
        Auth["AuthManager.ts<br/>QR/Pairing auth & reconnection"]
        Cache["CacheManager.ts<br/>LRU caching for permissions & metadata"]
        Command["CommandRegistry.ts<br/>Command registration & aliases"]
        Context["MessageContext.ts<br/>Message wrapper & helper methods"]
        Plugin["PluginLoader.ts<br/>Dynamic command loading"]
    end

    Core --> Middleware

    subgraph Middleware ["Middleware Pipeline"]
        direction LR
        Cooldown["Cooldown"]
        AntiSpam["AntiSpam"]
        Permission["Permission"]
        Mute["Mute"]
        AntiLink["AntiLink"]
        AntiArab["AntiArab"]
        Validation["Validation"]
        Logger["Logger"]
        Registration["Registration"]
        PinVerify["PinVerify"]
        VaniaToggle["VaniaToggle"]
        ChatSummary["ChatSummary"]
    end

    Middleware --> Services

    subgraph Services ["Services Layer"]
        direction TB
        S1["Database"]
        S2["Permission"]
        S3["Download"]
        S4["Moderation"]
        S5["External"]
        S6["SubBot"]
        S7["System"]
        S8["Game"]
        S9["Economy"]
        S10["RPG"]
        S11["Audio"]
        S12["Creative"]
        S13["Study"]
        S14["Translator"]
        S15["Webhook"]
        S16["Media"]
    end

    Services --> Persistence

    subgraph Persistence ["Persistence Layer"]
        direction LR
        SQLite["SQLite (Primary)"]
        MongoDB["MongoDB (Backup)"]
        Redis["Redis (Cache)"]
    end

    Persistence --> SubBot

    subgraph SubBot ["SubBot Orchestrator"]
        direction LR
        Orch["OrchestratorService"]
        Health["Health Check"]
        Watchdog["Watchdog"]
        Recovery["Recovery"]
    end

    style Core fill:#1a1a2e,stroke:#16213e,color:#eee
    style Middleware fill:#2d1b4e,stroke:#4a2c6e,color:#eee
    style Services fill:#1b3a2a,stroke:#2d5a3e,color:#eee
    style Persistence fill:#3a2a1a,stroke:#5a4a2e,color:#eee
    style SubBot fill:#2a1a3a,stroke:#4a2a5e,color:#eee
```

## Core Components

### Client (`Client.ts`)

The central hub that:
- Processes incoming WhatsApp messages
- Executes middleware pipeline
- Routes commands to handlers
- Manages real-time anti-spam

**Key Features:**
- Real-time anti-spam tracking (3 msg/sec, 20 msg/min max)
- Message deduplication after restarts
- Graceful reconnection with exponential backoff

### AuthManager (`AuthManager.ts`)

Manages WhatsApp Web authentication:
- QR code authentication
- Pairing code authentication
- Session persistence (encrypted files)
- Auto-reconnection (up to 20 attempts)

### CacheManager (`CacheManager.ts`)

Unified LRU caching:
- Permissions cache
- Group metadata cache
- User/participant cache
- Message deduplication cache

## Multi-Instance System

The Orchestrator manages up to 50 SubBot instances:

```
┌─────────────────────────────────────────────────────────────┐
│                    OrchestratorService                      │
├─────────────────────────────────────────────────────────────┤
│  ◉ Health checks every 60s                                  │
│  ◉ Auto-restart within 10s                                  │
│  ◉ Exponential backoff reconnection                         │
│  ◉ Quarantine failed bots                                   │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

```
1. WhatsApp message received
2. Client parses message
3. Middleware pipeline executes
4. Command resolution
5. Handler execution
6. Service logic
7. Database persistence
8. Response to WhatsApp
```

## Design Principles

| Principle | Implementation |
|-----------|-------------|
| **Isolation** | Each SubBot runs in process isolation |
| **Circuit Breaker** | AI provider fallback on failures |
| **Graceful Degradation** | SQLite → MongoDB fallback |
| **Idempotent Migrations** | Safe to run multiple times |
| **Event-Driven** | Async message processing |

## Related Pages

- [Core](./Core.md)
- [Middlewares](./Middlewares.md)
- [Orchestrator](./Orchestrator.md)
- [Repositories](./Repositories.md)
- [Database Services](../Services/Database-Services.md)
- [External Services](../Services/External-Services.md)