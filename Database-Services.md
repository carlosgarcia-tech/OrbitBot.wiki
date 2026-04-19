# Database Services

Services for data persistence with SQLite (primary) and MongoDB (backup) support.

## Overview

```mermaid
mindmap
  root((Database Services))
    Database.ts
      Main interface
    Adapters
      SQLiteAdapter.ts
        SQLite operations
      MongoDatabase.ts
        MongoDB backup
      JsonDatabase.ts
        JSON fallback
    Core
      DatabaseMigration.ts
        Schema migrations
      DatabaseQueryOptimizer.ts
        Query speed
      BatchWriter.ts
        Batch writes
    Domain
      LevelService.ts
        User levels
      UserService.ts
        User data
      GroupService.ts
        Group data
```

## Files

| File | Category |
|------|----------|
| `Database.ts` | Main |
| `SQLiteAdapter.ts` | Adapter |
| `MongoDatabase.ts` | Adapter |
| `JsonDatabase.ts` | Adapter |
| `DatabaseMigration.ts` | Management |
| `DatabaseQueryOptimizer.ts` | Optimization |
| `LevelService.ts` | User data |
| `UserService.ts` | User data |
| `GroupService.ts` | Group data |
| `BatchWriter.ts` | Performance |

---

## Database.ts

Central database interface.

### Interface

```typescript
interface IDatabase {
  initialize(): Promise<void>
  get(table: string): Promise<any>
  set(table: string, key: string, value: any): Promise<void>
  delete(table: string, key: string): Promise<void>
  query(sql: string, params?: any[]): Promise<any[]>
  isInitialized(): boolean
}
```

### Usage

```typescript
import { getDatabase } from '@/repositories/Database.js'

const db = getDatabase()
const user = await db.get('users', userJid)
await db.set('users', userJid, { ...user, level: 2 })
```

---

## SQLiteAdapter.ts

SQLite implementation with column filtering.

### Key Features

- **Column filtering**: Filters columns that don't exist in schema
- **Batch writes**: Groups multiple writes
- **Indexes**: Optimizes common queries

### Column Filtering

SQLite doesn't support `ALTER TABLE`. The adapter handles this:

```typescript
async set(table: string, key: string, data: object) {
  // Get actual table columns
  const columns = await this.getColumns(table)

  // Filter data to existing columns only
  const filtered = {}
  for (const [key, value] of Object.entries(data)) {
    if (columns.includes(key)) {
      filtered[key] = value
    }
  }

  return this.insertOrUpdate(table, key, filtered)
}
```

### Query Methods

| Method | Description |
|--------|-------------|
| `get(table, key)` | Get single row |
| `set(table, key, data)` | Insert/update row |
| `delete(table, key)` | Remove row |
| `query(sql, params)` | Raw SQL query |
| `all(table, filter)` | Get multiple rows |

---

## MongoDatabase.ts

MongoDB adapter for horizontal scaling.

### Configuration

```env
DB_TYPE=mongodb
MONGODB_URI=mongodb://localhost:27017/vaniabot
```

### Collections

| Collection | Purpose |
|------------|---------|
| `users` | User profiles |
| `groups` | Group metadata |
| `economy` | Balances |
| `subbots` | Bot instances |
| `runtime_state` | Bot state |

### Schema Validation

MongoDB schemas are enforced via Mongoose-like validators.

---

## JsonDatabase.ts

JSON file-based fallback for simple deployments.

### Storage

```
data/
├── users.json
├── groups.json
└── economy.json
```

### Usage

```typescript
// Only used if DB_TYPE=json
const db = new JsonDatabase()
```

---

## DatabaseMigration.ts

Automatic schema migrations.

### Migration Interface

```typescript
interface Migration {
  version: number
  description: string
  up(db: Database): Promise<void>
  down?(db: Database): Promise<void>
}
```

### Running Migrations

```typescript
const migrator = new DatabaseMigration(db)

// Run on startup
await migrator.runMigrations()
```

### Version Management

| Version | Description |
|---------|------------|
| 1 | User table |
| 2 | Group table |
| 3 | Economy tables |
| ... | ... |
| 22 | Persistence tables |

---

## LevelService.ts

User level and XP tracking.

### Level Formula

```
XP required = level * 100
```

| Level | XP Required | Rank |
|-------|------------|------|
| 1 | 100 | Newbie |
| 2 | 200 | Beginner |
| 5 | 500 | Regular |
| 10 | 1000 | Veteran |
| 20 | 2000 | Elite |
| 50 | 5000 | Master |

### XP Sources

| Action | XP |
|--------|-----|
| Command use | 1-5 |
| Daily bonus | 10 |
| Quiz correct | 5-15 |
| Work | 5-20 |

---

## UserService.ts

User profile management.

### User Data

```typescript
interface User {
  jid: string
  name: string
  level: number
  xp: number
  money: number
  bank: number
  achievements: string[]
  inventory: Item[]
  pet?: Pet
  class?: CharacterClass
  stats: {
    commands: number
    gamesWon: number
    correctQuiz: number
  }
}
```

### Methods

| Method | Description |
|--------|-------------|
| `get(jid)` | Get user profile |
| `create(jid)` | Create new user |
| `update(jid, data)` | Update profile |
| `delete(jid)` | Remove user |

---

## GroupService.ts

Group metadata management.

### Group Data

```typescript
interface Group {
  jid: string
  name: string
  onlyBot: boolean
  welcome?: WelcomeConfig
  goodbye?: GoodbyeConfig
  antiSpam: boolean
  antiLink: boolean
  antiArab: boolean
  muteList: string[]
  warnCount: Map<string, number>
  pinnedMessage?: string
}
```

---

## BatchWriter.ts

Optimizes database writes by batching.

### Usage

```typescript
import { BatchWriter } from '@/services/database/BatchWriter.js'

const writer = new BatchWriter()

// Queue multiple writes
writer.queue('users', jid1, data1)
writer.queue('users', jid2, data2)

// Flush all at once
await writer.flush()
```

### Benefits

| Metric | Improvement |
|--------|------------|
| I/O operations | -70% |
| Transaction overhead | -80% |

---

## Related Pages

- [Repositories](../Architecture/Repositories.md)
- [Permission Services](./Permission-Services.md)
- [System Services](./System-Services.md)