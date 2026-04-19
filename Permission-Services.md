# Permission Services

Services for managing user and bot permissions in groups.

## Overview

```mermaid
mindmap
  root((Permission Services))
    PermissionService.ts
      Main interface
    UserPermissionChecker.ts
      User checks
    BotPermissionChecker.ts
      Bot checks
    GroupMetadataCache.ts
      Group cache
    JidService.ts
      JID handling
    LidResolver.ts
      LID resolution
```

## Files

| File | Purpose |
|------|---------|
| `PermissionService.ts` | Main interface |
| `UserPermissionChecker.ts` | User permission checks |
| `BotPermissionChecker.ts` | Bot admin checks |
| `GroupMetadataCache.ts` | Group metadata caching |
| `JidService.ts` | JID utilities |
| `LidResolver.ts` | LID resolution |

---

## PermissionService.ts

Main permission interface.

### Permission Levels

| Level | Value | Description |
|-------|-------|-------------|
| `NONE` | 0 | Anyone can use |
| `MEMBER` | 1 | Group member required |
| `GROUP_ADMIN` | 2 | Group admin required |
| `OWNER` | 3 | Bot owner required |
| `BOT_ADMIN` | 4 | Bot must be admin |

### Interface

```typescript
class PermissionService {
  async getUserLevel(jid: string, groupJid?: string): Promise<PermissionLevel>
  async isGroupAdmin(jid: string, groupJid: string): Promise<boolean>
  async isBotAdmin(groupJid: string): Promise<boolean>
  async canExecute(ctx: MessageContext): Promise<boolean>
}
```

---

## UserPermissionChecker.ts

Checks user permission levels.

### Check Order

```
1. Is bot owner? → OWNER
2. Is group admin? → GROUP_ADMIN  
3. Is group member? → MEMBER
4. Otherwise → NONE
```

### Usage

```typescript
const level = await userPermissionChecker.getLevel(userJid, groupJid)

// Check if can use command
const canUse = await userPermissionChecker.canUse(userJid, groupJid, requiredLevel)
```

---

## BotPermissionChecker.ts

Checks if bot has required permissions in group.

### Required Permissions

| Action | Permission |
|--------|------------|
| Delete messages | Delete messages |
| Kick users | Remove members |
| Promote | Promote group participants |
| Change group info | Edit group info |
| Send messages | (Always needed) |

### Methods

```typescript
// Check if bot is admin
const isAdmin = await botPermissionChecker.isAdmin(groupJid)

// Check specific permission
const canDelete = await botPermissionChecker.canDelete(groupJid)
const canKick = await botPermissionChecker.canKick(groupJid)
```

---

## GroupMetadataCache.ts

Caches group metadata for performance.

### Cache Configuration

```typescript
const cacheConfig = {
  ttl: 1800000, // 30 minutes
  maxSize: 500
}
```

### Cached Data

```typescript
interface CachedGroup {
  jid: string
  subject: string
  participants: Participant[]
  owner: string
  admin: string[]
  created: number
}
```

### Usage

```typescript
const metadata = await groupMetadataCache.get(groupJid)
await groupMetadataCache.invalidate(groupJid)
```

---

## JidService.ts

Utilities for JID (WhatsApp ID) handling.

### JID Types

| Type | Format | Example |
|------|--------|---------|
| Personal | `number@c.us` | `5215512345678@c.us` |
| Group | `number@g.us` | `1234567890@g.us` |
| Status | `number@status` | `5215512345678@status` |
| Bot | `number@s.whatsapp.net` | `bot@s.whatsapp.net` |

### Methods

```typescript
// Parse JID
const parts = jidService.parse(jid)
// { type: 'user', number: '5215512345678', device: undefined }

// Extract number
const number = jidService.extractNumber(jid) // '5215512345678'

// Convert to LID
const lid = jidService.toLID(jid) // '5215512345678'

// Check type
const isGroup = jidService.isGroup(jid)
const isUser = jidService.isUser(jid)
```

---

## LidResolver.ts

Resolves LID (Legacy ID) to current JID.

### What is LID?

LID is WhatsApp's internal identifier format. When a user changes numbers, the LID stays the same.

### Resolution

```typescript
const resolver = new LidResolver()

// Resolve LID to current JID
const currentJid = await resolver.resolve(lid)
// '5215512345678@c.us'

// Resolve with caching
const cachedJid = await resolver.resolveCached(lid)
```

### Cache

| TTL | Max Entries |
|-----|-------------|
| 1 hour | 1000 |

---

## Usage in Commands

```typescript
// In command handler
async execute(ctx: MessageContext) {
  // Check user permission
  const level = await ctx.loadPermissions()
  if (level < PermissionLevel.GROUP_ADMIN) {
    return ctx.reply('⚠️ Requires group admin')
  }

  // Check bot permission
  if (!await ctx.loadBotPermissions().canDelete()) {
    return ctx.reply('⚠️ I need admin to delete messages')
  }

  // ... continue with command
}
```

---

## Related Pages

- [Core](../Architecture/Core.md)
- [Middlewares](../Architecture/Middlewares.md)
- [Admin Commands](../Commands/Admin-Commands.md)