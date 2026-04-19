# Orchestrator

The Orchestrator manages multiple SubBot instances, providing health monitoring, auto-recovery, and process isolation.

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    OrchestratorService                      │
├─────────────────────────────────────────────────────────────┤
│  Health Check  ──▶  Every 60s interval                     │
│  Watchdog      ──▶  Stale connection detection             │
│  Recovery      ──▶  Auto-reconnect                         │
│  Quarantine    ──▶  Failed bot isolation                   │
└─────────────────────────────────────────────────────────────┘
```

## Files

| File | Purpose |
|------|---------|
| `OrchestratorService.ts` | Central lifecycle management |
| `RecoveryService.ts` | Auto-reconnection logic |
| `WatchdogService.ts` | Health monitoring |
| `index.ts` | Exports |

---

## OrchestratorService

The main orchestrator that manages all SubBot instances.

### Features

| Feature | Value |
|---------|-------|
| Max instances | 50 |
| Health check interval | 60s |
| Reconnect timeout | 5 min |
| Max reconnect attempts | 5 |

### Configuration

```typescript
interface OrchestratorConfig {
  enableWatchdog: boolean   // Default: true
  enableRecovery: boolean    // Default: true
  enableHeartbeat: boolean  // Default: true
  healthCheckIntervalMs: number  // Default: 60000
  reconnectTimeoutMs: number      // Default: 300000
  maxReconnectAttempts: number   // Default: 5
}
```

### Methods

| Method | Description |
|--------|-------------|
| `start()` | Initialize orchestrator |
| `stop()` | Stop all instances |
| `getStatus()` | Get running status |
| `loadActiveBots()` | Load saved instances |

---

## RecoveryService

Handles automatic reconnection for disconnected bots.

### Reconnection Strategy

```
1. Detect disconnect
2. Wait exponential backoff
   - Base: 1s
   - Max: 60s
3. Attempt reconnection
4. If fail → increment attempts
5. If max attempts → quarantine
6. If success → reset attempts
```

### Quarantine Logic

Bots that fail to reconnect multiple times are quarantined:

```typescript
interface QuarantineConfig {
  maxQuarantineAttempts: number  // Default: 3
  quarantineDurationMs: number // Default: 300000 (5 min)
  maxQuarantineTime: number    // Default: 3 (max quarantine cycles)
}
```

### Quarantine States

| State | Description |
|-------|------------|
| `ACTIVE` | Running normally |
| `RECONNECTING` | Attempting to reconnect |
| `QUARANTINE` | Isolated, waiting |
| `DEAD` | Permanent failure |

---

## WatchdogService

Monitors bot health and triggers recovery for stale connections.

### Health Check

```
Every 60 seconds:
1. Check connection state
2. Send ping
3. If no response → mark stale
4. If stale → trigger recovery
```

### Stale Detection

| Metric | Threshold |
|--------|----------|
| Ping timeout | 30s |
| Max missed pings | 3 |
| Last message age | 5 min |

---

## Process Isolation

Each SubBot runs in isolated process:

```
Main Process (VaniaBot)
    │
    ├── SubBot Process 1 (session-1)
    ├── SubBot Process 2 (session-2)
    ├── ...
    └── SubBot Process N (session-N)
```

### Benefits

| Benefit | Description |
|---------|-------------|
| **Crash isolation** | One crash ≠ all crash |
| **Memory isolation** | Each instance has own heap |
| **State isolation** | No shared mutable state |

---

## Lifecycle Flow

```mermaid
flowchart TD
    Start(["1. START"]) --> Load["2. Load sessions from database"]
    Load --> Init["3. Initialize SubBotManager"]
    Init --> Timer["4. Start health check timer"]
    Timer --> Loop["5. HEALTH CHECK LOOP (every 60s)"]

    Loop --> Decision{Check status}
    
    Decision -->|Connected| Continue["Continue"]
    Continue --> Loop
    
    Decision -->|Stale| Recovery["Trigger recovery"]
    Recovery --> Loop
    
    Decision -->|Error| Quarantine["Quarantine"]
    Quarantine --> Stop(["6. STOP"])

    style Start fill:#4caf50,stroke:#2e7d32,color:#fff
    style Stop fill:#f44336,stroke:#c62828,color:#fff
    style Loop fill:#2196f3,stroke:#0b5e9e,color:#fff
    style Decision fill:#ff9800,stroke:#e65100,color:#fff
    style Recovery fill:#ffc107,stroke:#ff8f00,color:#333
    style Quarantine fill:#9c27b0,stroke:#6a1b9a,color:#fff
```

---

## Runtime State Repository

Tracks per-bot runtime state in database:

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
  createdAt: Date
  updatedAt: Date
}
```

---

## Related Pages

- [Architecture Overview](./Architecture-Overview.md)
- [Core](./Core.md)
- [SubBot Services](../Services/SubBot-Services.md)
- [Repositories](./Repositories.md)
- [System Services](../Services/System-Services.md)