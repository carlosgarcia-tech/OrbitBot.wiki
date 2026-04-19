# Repositories

The repository layer provides data persistence abstraction, supporting both SQLite (primary) and MongoDB (backup).

## Overview

```mermaid
classDiagram
    direction TB
    
    class Database {
        <<interface>>
        +Main DB operations
    }
    
    class RuntimeStateRepository {
        +Runtime state management
    }
    
    class ProcessedMessagesRepository {
        +Message deduplication
    }
    
    class SubBotRepository {
        +SubBot CRUD
    }
    
    class Index {
        +Exports
        +Dependency Injection
    }
    
    Database <|-- RuntimeStateRepository
    Database <|-- ProcessedMessagesRepository
    Database <|-- SubBotRepository
    Index --> Database
    Index --> RuntimeStateRepository
    Index --> ProcessedMessagesRepository
    Index --> SubBotRepository
```

## Files

| File | Purpose |
|------|---------|
| `Database.ts` | SQLite wrapper, migrations, queries |
| `RuntimeStateRepository.ts` | Bot runtime state tracking |
| `ProcessedMessagesRepository.ts` | Message deduplication |
| `SubBotRepository.ts` | SubBot entity management |
| `index.ts` | Exports and dependency injection |

---

## Database.ts

SQLite wrapper using sql.js with migrations and query building.

### Migrations System

Migrations run automatically on startup:

```typescript
interface Migration {
  version: number
  description: string
  up: (db: Database) => Promise<void>
  down?: (db: Database) => Promise<void>
}
```

### Migration Process

```
1. Check current version in _meta table
2. Find all pending migrations
3. Run each migration in order
4. Update version in _meta
5. Log results
```

### Migration Version History

| Version | Description |
|---------|------------|
| 1 | Initial schema |
| 2 | User profiles |
| 3 | Groups |
| 4 | Economy |
| 5 | Shop |
| 6 | NPCs |
| 7 | Pets |
| 8 | Daily missions |
| 9 | Quiz |
| 10 | Achievements |
| 11 | Anti-spam |
| 12 | Moderation logs |
| 13 | SubBots |
| 14 | Licenses |
| 15 | Reminders |
| 16 | Polls |
| 17 | Listas |
| 18 | Prime |
| 19 | Runtime state |
| 20 | Anti-delete |
| 21 | Welcome/goodbye |
| 22 | Persistence tables |

### Schema Tables

| Table | Purpose |
|-------|---------|
| `_meta` | Migration version tracking |
| `users` | User profiles and stats |
| `groups` | Group metadata |
| `economy` | User balances |
| `shop` | Shop items |
| `npcs` | NPC entities |
| `pets` | Pet data |
| `missions` | Daily missions |
| `quiz` | Quiz data |
| `achievements` | User achievements |
| `antispam` | Anti-spam data |
| `moderation` | Ban/mute/warn logs |
| `subbots` | SubBot instances |
| `licenses` | Group licenses |
| `reminders` | Scheduled reminders |
| `polls` | Group polls |
| `listas` | Game lists |
| `runtime_state` | Bot runtime tracking |

---

## SQLiteAdapter

Handles SQLite-specific operations.

### Column Filtering

SQLite doesn't support adding columns via ALTER TABLE. The adapter filters columns:

```typescript
async set(table: string, key: string, data: object) {
  // Get columns from table schema
  const columns = await this.getColumns(table)

  // Filter data to only existing columns
  const filtered = {}
  for (const [key, value] of Object.entries(data)) {
    if (columns.includes(key)) {
      filtered[key] = value
    }
  }

  // Insert/update with filtered data
  return this.insert(table, filtered)
}
```

### Query Optimization

| Technique | Purpose |
|-----------|---------|
| Indexed columns | Faster queries |
| Batch writes | Reduce I/O |
| Prepared statements | Prevent SQL injection |

---

## MongoDB Integration

For horizontal scaling, MongoDB can be used as fallback:

```env
DB_TYPE=mongodb
MONGODB_URI=mongodb://localhost:27017/vaniabot
```

### Database Switcher

`DatabaseSwitcher.ts` handles SQLite ↔ MongoDB:

```typescript
class DatabaseSwitcher {
  async getDatabase(): Promise<Database> {
    if (DB_TYPE === 'mongodb') {
      return new MongoDatabase()
    }
    return new SQLiteDatabase()
  }
}
```

---

## RuntimeStateRepository

Tracks runtime state for each SubBot:

```typescript
interface RuntimeState {
  botId: string
  status: 'ACTIVE' | 'RECONNECTING' | 'QUARANTINE' | 'DEAD'
  heartbeat: Date
  connectionStatus: string
  reconnectAttempts: number
  errors: string[]
  lastError: Date
  quarantineLevel: number
}
```

### Usage

```typescript
const state = await runtimeStateRepository.get(botId)
await runtimeStateRepository.update(botId, { status: 'RECONNECTING' })
```

---

## ProcessedMessagesRepository

Prevents duplicate message processing:

```typescript
// On startup
const recent = await processedMessagesRepository.getRecent(hours = 2)

// For each incoming message
const existing = await processedMessagesRepository.get(messageId)
if (existing) {
  return // Already processed
}
await processedMessagesRepository.set(messageId, Date.now())
```

### Retention

| Setting | Value |
|---------|-------|
| Retention period | 2 hours |
| Cleanup | On startup + hourly |

---

## SubBotRepository

Manages SubBot entity storage:

```typescript
interface SubBotEntity {
  name: string
  ownerJid: string
  sessionData: string // Encrypted
  settings: {
    prefix: string
    name: string
    autoReply: boolean
  }
  status: 'running' | 'stopped'
  createdAt: Date
}
```

### Methods

| Method | Description |
|--------|-------------|
| `create(entity)` | Create new SubBot |
| `get(id)` | Get by ID |
| `list()` | List all |
| `update(id, data)` | Update settings |
| `delete(id)` | Remove SubBot |

---

## Related Pages

- [Architecture Overview](./Architecture-Overview.md)
- [Orchestrator](./Orchestrator.md)
- [Database Services](../Services/Database-Services.md)
- [SubBot Services](../Services/SubBot-Services.md)