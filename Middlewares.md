# Middlewares

The middleware layer provides a pipeline of filters that process every message before it reaches command handlers.

## Middleware Pipeline

```
Message → Cooldown → AntiSpam → Permission → Mute → AntiLink → AntiArab → Validation → Logger → Command
```

Middleware execution order is defined in `Client.ts` and can be modified there.

---

## Middleware Files (16 total)

| Middleware | File | Purpose |
|----------|------|---------|
| **Cooldown** | `CooldownMiddleware.ts` | Enforce command cooldowns |
| **AntiSpam** | `AntiSpamMiddleware.ts` | Track message rates, auto-expel |
| **Permission** | `PermissionMiddleware.ts` | Validate user/bot permissions |
| **Mute** | `MuteMiddleware.ts` | Block messages from muted users |
| **Antilink** | `AntilinkMiddleware.ts` | Prevent link posting |
| **AntiArab** | `AntiArabMiddleware.ts` | Filter Arabic characters |
| **Validation** | `ValidationMiddleware.ts` | Validate command args |
| **Logger** | `LoggerMiddleware.ts` | Audit trail logging |
| **Registration** | `RegistrationMiddleware.ts` | Auto-register new users |
| **PinVerify** | `PinVerificationMiddleware.ts` | Require PIN for commands |
| **VaniaToggle** | `VaniaToggleMiddleware.ts` | Per-group bot on/off |
| **AutoRegister** | `AutoRegisterMiddleware.ts` | Register on first message |
| **ChatSummary** | `ChatSummaryMiddleware.ts` | AI chat summaries |
| **SubBotOwnerBlock** | `SubBotOwnerBlockMiddleware.ts` | Block subbot owners |
| **MiddlewareCache** | `MiddlewareCache.ts` | Cache middleware state |
| **Base** | `Middleware.ts` | Abstract base class |

---

## CooldownMiddleware

Enforces rate limiting per command per user.

```typescript
// Example cooldown config
const command = {
  cooldown: 5000 // 5 seconds
}
```

| Property | Type | Description |
|----------|------|------------|
| `cooldown` | number | Milliseconds between uses |

---

## AntiSpamMiddleware

Tracks message rates per user in groups.

### Configuration

```typescript
const antiSpamConfig = {
  maxWarnings: 3,
  autoKickAfterWarnings: true,
  warnDuration: 60000, // 1 min
}
```

### Thresholds

| Metric | Limit |
|--------|-------|
| Max messages/minute | 20 |
| Max/warnings before kick | 3 |
| Warning duration | 1 min |

### Behavior

1. First warning at 15 msg/min
2. Second warning at 18 msg/min
3. Kick at 20 msg/min

---

## PermissionMiddleware

Validates user and bot permission levels.

### Permission Levels

| Level | Value | Description |
|-------|-------|------------|
| `NONE` | 0 | Anyone |
| `MEMBER` | 1 | Group member |
| `GROUP_ADMIN` | 2 | Group admin |
| `OWNER` | 3 | Bot owner |
| `BOT_ADMIN` | 4 | Bot (needs admin) |

### Check Order

```
1. Is owner? → Allow
2. Bot needs admin? → Check bot admin
3. Command needs owner? → Check owner
4. Check user permission level
```

### Bot Admin Requirement

Some commands require the bot to be an admin to function:
- Delete messages
- Kick users
- Change group info

---

## MuteMiddleware

Blocks messages from muted users.

### Configuration

```typescript
const muteConfig = {
  deleteMessages: true,
  notifyOnMute: false,
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `deleteMessages` | true | Delete user's messages |
| `notifyOnMute` | false | Notify when user tries to speak |

---

## AntilinkMiddleware

Prevents link posting in groups.

### Configuration

```typescript
const antilinkConfig = {
  deleteLink: true,
  warnUser: true,
  kickAfterWarnings: 3,
  allowedDomains: ['github.com'], // Whitelist
}
```

### Exception Handling

- Group admins can post links
- Owner can post links
- Whitelisted domains pass through

---

## AntiArabMiddleware

Filters messages containing Arabic characters.

### Configuration

```typescript
const antiArabConfig = {
  deleteMessage: true,
  warnUser: true,
  kickAfterWarnings: 2,
}
```

| Setting | Default |
|---------|--------|
| `deleteMessage` | true |
| `warnUser` | true |
| `kickAfterWarnings` | 2 |

---

## ValidationMiddleware

Validates command arguments before execution.

### Checks

- Required parameters present
- Parameter types correct
- Argument count within limits

---

## LoggerMiddleware

Logs command executions for audit trail.

### Logged Information

```typescript
const logEntry = {
  command: string,
  user: string,
  group: string,
  timestamp: Date,
  args: string[],
  success: boolean,
  duration: number,
}
```

---

## PinVerificationMiddleware

Requires PIN for sensitive commands.

### Protected Commands

```
.promote, .demote, .ban, .kick, .setplan
```

### PIN Storage

PIN is stored in group metadata:
```
.group-pin: "1234" // 4-digit PIN
```

---

## VaniaToggleMiddleware

Enables/disables bot per group.

### Group Metadata

```typescript
groupMeta = {
  'only-bot': false // true = bot disabled
}
```

### Behavior

| State | Effect |
|-------|-------|
| `false` | Bot responds normally |
| `true` | Bot ignores all messages |

---

## Implementing Custom Middleware

### Base Interface

```typescript
import type { IMiddleware } from '@/types/index.js'

class MyMiddleware implements IMiddleware {
  async execute(ctx: MessageContext): Promise<boolean> {
    // Return false to stop pipeline
    // Return true to continue
    return true
  }
}
```

### Registration

Add to `Client.ts`:

```typescript
import { MyMiddleware } from './middlewares/MyMiddleware.js'

const middlewares: IMiddleware[] = [
  new CooldownMiddleware(),
  new MyMiddleware(), // Your custom middleware
  // ...
]
```

---

## Related Pages

- [Architecture Overview](./Architecture-Overview.md)
- [Core](./Core.md)
- [System Services](../Services/System-Services.md)