# SubBot Services

Services for managing multiple WhatsApp instances (SubBots).

## Overview

```mermaid
flowchart TB
    subgraph SubBot ["SubBot Services"]
        direction LR
        
        M["SubBotManager.ts<br/>Main manager"]
        
        subgraph Components ["Components"]
            direction TB
            I["SubBotInstance.ts<br/>Instance class"]
            D["SubBotDatabase.ts<br/>Database layer"]
            E["EncryptedAuthState.ts<br/>Encryption"]
        end
        
        M --> Components
    end

    style M fill:#3f51b5,stroke:#1a237e,color:#fff
    style I fill:#5c6bc0,stroke:#3f51b5,color:#fff
    style D fill:#5c6bc0,stroke:#3f51b5,color:#fff
    style E fill:#7e57c2,stroke:#5e35b1,color:#fff
```

## Files

| File | Purpose |
|------|---------|
| `SubBotManager.ts` | Main manager |
| `SubBotInstance.ts` | Instance class |
| `SubBotDatabase.ts` | Database operations |
| `SubBotDatabase.json.ts` | JSON fallback |

---

## SubBotManager.ts

Central manager for all SubBot instances.

### Features

| Feature | Value |
|---------|-------|
| Max instances | 50 |
| Process isolation | ✓ |
| Encrypted sessions | ✓ |
| Health monitoring | ✓ |
| Auto-recovery | ✓ |

### Interface

```typescript
class SubBotManager {
  async create(name: string, ownerJid: string): Promise<SubBotInstance>
  async start(id: string): Promise<void>
  async stop(id: string): Promise<void>
  async delete(id: string): Promise<void>
  async restart(id: string): Promise<void>
  async list(): Promise<SubBot[]>
  async getStatus(id: string): Promise<BotStatus>
}
```

### Create Instance

```typescript
const bot = await subBotManager.create('MyBot', ownerJid)
// Creates new session in subbots/MyBot/
```

---

## SubBotInstance.ts

Represents a single SubBot instance.

### Properties

```typescript
class SubBotInstance {
  id: string
  name: string
  ownerJid: string
  status: 'running' | 'stopped' | 'error'
  sessionPath: string
  settings: BotSettings
  createdAt: Date
}
```

### Settings

```typescript
interface BotSettings {
  prefix: string      // Command prefix
  name: string       // Display name
  autoReply: boolean // Auto-respond
  aiEnabled: boolean // AI enabled
  economyEnabled: boolean // Economy system
}
```

### Instance Lifecycle

```mermaid
stateDiagram-v2
    [*] --> CREATE : 🟢
    CREATE --> INITIALIZE : 🟡
    INITIALIZE --> START : 🟡
    START --> RUNNING : 🟢
    RUNNING --> STOPPED : 🔴 STOP
    RUNNING --> ERROR : 🔴 Error
    ERROR --> RECOVERY : 🟡 Recovery
    RECOVERY --> RUNNING : 🟢 Success
    STOPPED --> [*]
```

---

## SubBotDatabase.ts

Database operations for SubBots.

### Schema

```typescript
interface SubBotRecord {
  id: string
  name: string
  ownerJid: string
  sessionData: string // Encrypted
  settings: BotSettings
  status: 'running' | 'stopped'
  createdAt: number
  updatedAt: number
}
```

### Methods

```typescript
// Create
await subBotDatabase.create({
  name: 'MyBot',
  ownerJid: 'owner@c.us',
  settings: { ... }
})

// Get
const bot = await subBotDatabase.get(id)

// List
const bots = await subBotDatabase.list()

// Update
await subBotDatabase.update(id, { status: 'running' })

// Delete
await subBotDatabase.delete(id)
```

---

## EncryptedAuthState.ts

Session encryption for security.

### Encryption

```typescript
import { encryptSession, decryptSession } from '@/services/subbot/EncryptedAuthState.js'

// Encrypt session data
const encrypted = await encryptSession(sessionData, encryptionKey)

// Decrypt session data
const decrypted = await decryptSession(encrypted, encryptionKey)
```

### Key Generation

```typescript
const key = generateEncryptionKey() // 32 bytes hex
// Store in .env: SESSION_ENCRYPTION_KEY=...
```

### Security

| Aspect | Implementation |
|--------|---------------|
| Algorithm | AES-256-GCM |
| Key derivation | PBKDF2 |
| IV | Random 12 bytes |

---

## SubBot Commands

### Create SubBot

```
.subbot crear <nombre>
```

Creates new SubBot instance.

### List SubBots

```
.subbot lista
```

Shows all SubBots.

### Start SubBot

```
.subbot iniciar <id>
```

Starts a stopped SubBot.

### Stop SubBot

```
.subbot detener <id>
```

Stops running SubBot.

### Use SubBot

```
.subbot usar <id>
```

Switch to SubBot context.

---

## Directory Structure

```
subbots/
├── bot_001/
│   ├── creds.json
│   ├── session.json
│   └── keys-@c.us/
├── bot_002/
│   └── ...
└── ...
```

---

## Integration with Orchestrator

SubBots integrate with the Orchestrator:

```typescript
// In OrchestratorService
async healthCheck() {
  for (const bot of this.activeBots) {
    const status = await bot.ping()
    if (!status.healthy) {
      await this.recoveryService.recover(bot.id)
    }
  }
}
```

---

## Related Pages

- [Orchestrator](../Architecture/Orchestrator.md)
- [Repositories](../Architecture/Repositories.md)
- [System Services](./System-Services.md)