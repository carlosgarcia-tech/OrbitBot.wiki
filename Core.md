# Core

The core layer provides the foundational infrastructure for message handling, authentication, caching, and command management.

## Files Overview

| File | Purpose |
|------|---------|
| `Client.ts` | Main WhatsApp client, message processing, event handling |
| `AuthManager.ts` | QR/Pairing authentication, session persistence |
| `CacheManager.ts` | LRU caching for permissions, groups, users |
| `CommandRegistry.ts` | Command registration, aliases, cooldown tracking |
| `MessageContext.ts` | Message wrapper with helper methods |
| `PluginLoader.ts` | Dynamic command plugin loading |

---

## Client.ts

The central hub that processes all WhatsApp messages and routes them through the system.

### Responsibilities

- **Message Processing**: Parse incoming messages, extract commands
- **Event Handling**: Group updates, presence, reactions
- **Middleware Execution**: Run the middleware pipeline
- **Command Routing**: Execute registered commands

### Key Features

#### Real-Time Anti-Spam

```typescript
class RealTimeAntiSpam {
  // Limits per user
  MAX_MESSAGES_PER_SECOND = 3
  MAX_MESSAGES_PER_MINUTE = 20
  BAN_DURATION = 5 minutes
}
```

| Metric | Value |
|--------|-------|
| Max msg/sec | 3 |
| Max msg/min | 20 |
| Auto-ban duration | 5 min |

#### Message Deduplication

Prevents command spam from queued messages after restarts:

```typescript
const message = await processedMessagesRepository.get(messageId)
if (message) {
  return // Already processed
}
// ... process command ...
await processedMessagesRepository.set(messageId, timestamp)
```

#### Reconnection Logic

| Parameter | Value |
|-----------|-------|
| Max attempts | 20 |
| Base delay | 1s |
| Max delay | 60s |
| Timeout | 120s |

---

## AuthManager.ts

Manages WhatsApp Web authentication and session persistence.

### Authentication Methods

#### QR Code

```bash
npm start
# Displays QR code to scan
```

#### Pairing Code

```bash
npm run code
# Displays 6-digit code to enter on phone
```

### Session Persistence

Sessions are stored encrypted in `vaniasession/`:

```
vaniasession/
├── creds.json      # Authentication credentials
├── session.json   # Session keys
└── keys-@c.us/    # Signal keys
```

### Auto-Reconnection

| Setting | Value |
|---------|-------|
| Max attempts | 20 |
| Base delay | 1s |
| Max delay | 60s |

```typescript
// Exponential backoff
const delay = Math.min(
  RECONNECT_BASE_DELAY * Math.pow(2, attempt),
  MAX_RECONNECT_DELAY
)
```

---

## CacheManager.ts

Unified LRU (Least Recently Used) caching system.

### Cache Types

| Cache | TTL | Max Size |
|-------|-----|----------|
| Permissions | 5 min | 1000 |
| Group metadata | 30 min | 500 |
| Users | 10 min | 2000 |
| Participants | 5 min | 3000 |
| Message deduplication | 60 min | 5000 |

### Usage

```typescript
const permissions = await cacheManager.get(
  'permission',
  groupJid,
  () => fetchPermissions(groupJid)
)
```

---

## CommandRegistry.ts

Central registry for all bot commands.

### Features

- Command registration
- Alias support
- Cooldown tracking
- Category organization

### Command Structure

```typescript
interface Command {
  name: string
  aliases: string[]
  description: string
  category: CommandCategory
  cooldown: number
  permissions: {
    user: PermissionLevel
    bot: PermissionLevel
  }
  execute: (ctx: MessageContext) => Promise<void>
}
```

### Categories

| Category | Description |
|----------|------------|
| `admin` | Moderation commands |
| `economy` | Economy system |
| `game` | Games |
| `media` | Media/Stickers |
| `utility` | Utilities |
| `owner` | Owner-only |
| `subbot` | SubBot management |

---

## MessageContext.ts

Wrapper for WhatsApp messages with helper methods.

### Properties

```typescript
class MessageContext {
  message: WAMessage
  client: WhatsAppClient
  args: string[]
  command: string
  sender: string
  groupJid?: string
  botJid: string
}
```

### Helper Methods

| Method | Description |
|--------|-------------|
| `reply(text)` | Reply to the message |
| `react(emoji)` | React to the message |
| `sendMessage(content)` | Send a new message |
| `loadPermissions()` | Load user/bot permissions |

---

## PluginLoader.ts

Dynamic loader for command plugins.

### Features

- Lazy loading (load on demand)
- Preload all commands
- Instance management

### Loading Process

```
1. Scan src/commands/*/*.ts
2. Import Command class
3. Register with CommandRegistry
4. Available for execution
```

---

## Related Pages

- [Architecture Overview](./Architecture-Overview.md)
- [Middlewares](./Middlewares.md)
- [Repositories](./Repositories.md)