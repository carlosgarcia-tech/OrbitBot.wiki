# Moderation Services

Services for group moderation: anti-spam, anti-link, anti-arab, and general moderation.

## Overview

```mermaid
classDiagram
    direction LR
    
    class ModerationService {
        +General moderation
    }
    
    class AntilinkService {
        +Link filtering
    }
    
    class AntiArabService {
        +Arabic filter
    }
    
    ModerationService --> AntilinkService
    ModerationService --> AntiArabService
```

## Files

| File | Purpose |
|------|---------|
| `ModerationService.ts` | Ban, kick, mute, warn |
| `AntilinkService.ts` | Link prevention |
| `AntiArabService.ts` | Arabic character filter |

---

## ModerationService.ts

Core moderation interface.

### Actions

| Action | Description | Requires Bot Admin |
|--------|-------------|-------------------|
| `ban` | Remove user permanently | Yes |
| `kick` | Remove user | Yes |
| `mute` | Temporary silence | Yes |
| `unmute` | Remove silence | Yes |
| `warn` | Warning strike | No |
| `unwarn` | Remove warning | No |
| `promote` | Make admin | Yes |
| `demote` | Remove admin | Yes |

### Service Interface

```typescript
class ModerationService {
  async ban(groupJid: string, userJid: string, reason?: string): Promise<void>
  async kick(groupJid: string, userJid: string, reason?: string): Promise<void>
  async mute(groupJid: string, userJid: string, duration: number, reason?: string): Promise<void>
  async unmute(groupJid: string, userJid: string): Promise<void>
  async warn(groupJid: string, userJid: string, reason?: string): Promise<number>
  async unwarn(groupJid: string, userJid: string): Promise<void>
  async promote(groupJid: string, userJid: string): Promise<void>
  async demote(groupJid: string, userJid: string): Promise<void>
}
```

### Mute Durations

| Duration | Code | Example |
|----------|------|---------|
| 5 minutes | `5m` | `.mute @user 5m` |
| 30 minutes | `30m` | `.mute @user 30m` |
| 1 hour | `1h` | `.mute @user 1h` |
| 1 day | `1d` | `.mute @user 1d` |
| Permanent | `perm` | `.mute @user perm` |

### Warn System

| Warns | Action |
|-------|--------|
| 1 | First warning |
| 2 | Second warning |
| 3 | Auto-kick |

---

## AntilinkService.ts

Prevents link posting in groups.

### Configuration

```typescript
const antilinkConfig = {
  deleteLink: true,          // Delete the message
  warnUser: true,          // Warn the user
  kickAfterWarns: 3,      // Kick after 3 warns
  allowedDomains: ['github.com', 'youtube.com'], // Whitelist
  allowedJids: []         // Whitelisted users
}
```

### Link Detection

| Type | Example | Detected |
|------|---------|----------|
| URL | `https://example.com` | ✓ |
| Domain | `google.com` | ✓ |
| Protocol | `http://`, `whatsapp://` | ✓ |

### Exceptions

| User Type | Effect |
|-----------|--------|
| Group admin | Can post links |
| Bot owner | Can post links |
| Whitelisted domain | Allowed |
| Whitelisted JID | Allowed |

---

## AntiArabService.ts

Filters Arabic/Middle Eastern characters.

### Purpose

Primarily for spam prevention in groups targeted by Arabic-language spam bots.

### Configuration

```typescript
const antiArabConfig = {
  deleteMessage: true,
  warnUser: true,
  kickAfterWarns: 2,
  allowedChars: [' ', '\n'] // Allow only these
}
```

### Detection

Detects ranges:
- Arabic: U+0600 to U+06FF
- Extended Arabic: U+0750 to U+077F
- Arabic Presentation: U+FB50 to U+FDFF

### Behavior

| Warnings | Action |
|----------|--------|
| 1 | Warning message |
| 2 | Kick from group |

---

## Integration with Middlewares

The services integrate with middlewares:

```
ModerationService
       │
       ├─── AntiSpamMiddleware ──> .antispam command
       │
       ├─── AntilinkMiddleware ──> .antilink command
       │
       └─── AntiArabMiddleware ──> .antiarab command
```

### Command Integration

```typescript
// .antispam command
await antiSpamService.setGroupConfig(groupJid, {
  enabled: true
})

// .antilink command
await antiLinkService.setGroupConfig(groupJid, {
  enabled: true,
  allowedDomains: whitelist
})

// .antiarab command
await antiArabService.setGroupConfig(groupJid, {
  enabled: true
})
```

---

## Logging

All moderation actions are logged:

```typescript
interface ModerationLog {
  groupJid: string
  action: 'ban' | 'kick' | 'mute' | 'warn'
  targetJid: string
  moderatorJid: string
  reason?: string
  timestamp: Date
}
```

### Query Logs

```typescript
const logs = await moderationService.getLogs(groupJid, {
  action: 'ban',
  limit: 50
})
```

---

## Related Pages

- [Middlewares](../Architecture/Middlewares.md)
- [Admin Commands](../Commands/Admin-Commands.md)
- [System Services](./System-Services.md)