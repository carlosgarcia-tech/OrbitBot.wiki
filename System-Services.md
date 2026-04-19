# System Services

Core system services for anti-call, anti-delete, welcome messages, caching, and more.

## Overview

```mermaid
classDiagram
    direction TB
    
    class SystemServices {
        +22 services total
    }
    
    class AntiAbuse {
        AntiCallService
        AntiDeleteService
        AntiSpamService
    }
    
    class RateLimit {
        CooldownService
        RateLimitService
    }
    
    class Resilience {
        CircuitBreakerService
        RetryService
        ResilienceService
    }
    
    class Cache {
        MemoryCacheService
        RedisCacheService
        RuntimeCache
    }
    
    class Core {
        LicenseService
        PrimeService
        VaniaToggleService
        PinVerificationService
    }
    
    class SystemMgmt {
        HealthCheckService
        SessionBackupService
        PersistenceService
        CleanupService
        ReportService
        ServiceManager
    }
    
    class Welcome {
        WelcomeService
    }
    
    SystemServices --> AntiAbuse
    SystemServices --> RateLimit
    SystemServices --> Resilience
    SystemServices --> Cache
    SystemServices --> Core
    SystemServices --> SystemMgmt
    SystemServices --> Welcome
```

## Files

### Security & Moderation

| File | Purpose |
|------|---------|
| `AntiCallService.ts` | Block/notify on calls |
| `AntiDeleteService.ts` | Log deleted messages |
| `AntiSpamService.ts` | Global anti-spam |
| `WelcomeService.ts` | Welcome messages |
| `VaniaToggleService.ts` | Per-group bot toggle |

### Caching

| File | Purpose |
|------|---------|
| `MemoryCacheService.ts` | In-memory LRU cache |
| `RedisCacheService.ts` | Redis-backed cache |
| `UnifiedCacheService.ts` | Unified cache interface |
| `RuntimeCache.ts` | Runtime memory cache |

### Resilience

| File | Purpose |
|------|---------|
| `CircuitBreakerService.ts` | Circuit breaker pattern |
| `ResilienceService.ts` | Error handling |
| `RetryService.ts` | Retry logic |

### Feature

| File | Purpose |
|------|---------|
| `LicenseService.ts` | Group licensing |
| `PrimeService.ts` | Premium features |
| `HealthCheckService.ts` | Health monitoring |
| `SessionBackupService.ts` | Session backup |
| `ReportService.ts` | Bug reports |

---

## AntiCallService.ts

Handles incoming WhatsApp calls.

### Configuration

```typescript
const config = {
  blockCalls: false,      // Block the call
  notifyOwner: true,    // Notify owner
  logCalls: true       // Log call
}
```

### Behavior

| Setting | Action |
|---------|--------|
| `blockCalls: true` | Reject incoming calls |
| `notifyOwner: true` | Send message to owner |
| `logCalls: true` | Record in database |

---

## AntiDeleteService.ts

Logs deleted messages.

### Usage

```typescript
// Enable for group
await antiDeleteService.enable(groupJid)

// Get deleted message
const deleted = await antiDeleteService.getDeleted(groupJid, messageId)
```

### Storage

| Setting | Value |
|---------|-------|
| Retention | 24 hours |
| Max stored | 100 per group |

---

## WelcomeService.ts

Welcome and goodbye messages.

### Configuration

```typescript
interface WelcomeConfig {
  enabled: boolean
  message: string    // Welcome text
  media?: string    // Image URL
  type: 'welcome' | 'goodbye'
}
```

### Variables

| Variable | Description |
|----------|-------------|
| `{user}` | User mention |
| `{name}` | User name |
| `{group}` | Group name |
| `{count}` | Member count |

### Example

```
Welcome {user} to {group}!
You are member #{count}
```

---

## CooldownService.ts

Per-user command cooldowns.

### Usage

```typescript
const cooldown = await cooldownService.check(userJid, command)
if (!cooldown.allowed) {
  return ctx.reply(`Wait ${cooldown.remaining}s`)
}
```

### Default Cooldowns

| Command Type | Cooldown |
|--------------|----------|
| Economy | 5s |
| Games | 10s |
| AI | 3s |
| Moderation | 2s |

---

## RateLimitService.ts

Global rate limiting.

### Configuration

```typescript
const config = {
  windowMs: 60000,    // 1 minute
  maxRequests: 100,   // Per window
  blockDuration: 60000 // 1 minute block
}
```

---

## LicenseService.ts

Group licensing system.

### Plans

| Plan | Duration | Features |
|------|----------|----------|
| Free | 7 days | Basic |
| Monthly | 30 days | Full |
| Permanent | Forever | All + priority |

### Check License

```typescript
const license = await licenseService.get(groupJid)
if (license.expired) {
  return ctx.reply('⚠️ License expired')
}
```

---

## HealthCheckService.ts

System health monitoring.

### Checks

| Check | Metric |
|-------|--------|
| Database | Connection alive |
| Memory | Usage < 90% |
| Cache | Hit rate |
| Sessions | Active count |

---

## SessionBackupService.ts

Automatic session backup.

### Schedule

| Setting | Value |
|---------|-------|
| Frequency | Every 6 hours |
| Retention | 5 backups |
| Location | `backups/` |

---

## UnifiedCacheService.ts

Unified caching interface.

### Backend

```typescript
// Configure backend
const cache = new UnifiedCacheService({
  backend: 'redis', // or 'memory'
  redis: 'redis://localhost:6379'
})
```

### Interface

```typescript
await cache.set('key', value, { ttl: 3600 })
const value = await cache.get('key')
await cache.delete('key')
```

---

## Related Pages

- [Architecture Overview](../Architecture/Architecture-Overview.md)
- [Repositories](../Architecture/Repositories.md)
- [Moderation Services](./Moderation-Services.md)