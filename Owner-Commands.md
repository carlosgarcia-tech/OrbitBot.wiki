# Owner Commands

Commands only available to bot owners.

---

## Owner Management

### .setowner

**Description**: Add or remove bot owners

**Domain**: owner

**Cooldown**: 5s

**Parameters**:
- `action` (required): "add" or "remove"
- `user` (required): @user mention

**Example**:
> .setowner add @user

**Response**:
```
✅ @user is now a bot owner
```

---

### .owners

**Description**: List all bot owners

**Domain**: owner

**Cooldown**: 3s

**Example**:
> .owners

**Response**:
```
👑 Bot Owners:
1. @owner1 (creator)
2. @owner2
```

---

## Resource Management

### .grant

**Description**: Grant resources to users

**Domain**: owner

**Cooldown**: 3s

**Parameters**:
- `resource` (required): money, xp, level
- `user` (required): @user mention
- `amount` (required): Amount

**Example**:
> .grant money @user 1000

**Response**:
```
✅ Granted 1000 coins to @user
```

---

## Statistics

### .stats

**Description**: View bot statistics

**Domain**: owner

**Aliases**: `.dashboard`

**Cooldown**: 10s

**Example**:
> .stats

**Response**:
```
📊 Bot Statistics

Groups: 45
Users: 2,340
Commands Today: 12,450

💰 Economy
Total Money: 5.2M
Daily Volume: 250K

📈 Activity
Top Command: .ai (3,240)
Active Users: 890
```

---

### .procesos

**Description**: View running processes

**Domain**: owner

**Cooldown**: 10s

**Example**:
> .procesos

**Response**:
```
⚙️ Running Processes

Main Bot: 🟢 Running (5d 12h)
SubBot_1: 🟢 Running
SubBot_2: 🔴 Stopped
...
```

---

### .procinfo

**Description**: Process information

**Domain**: owner

**Cooldown**: 10s

**Example**:
> .procinfo

**Response**:
```
📊 Process Info

Memory: 245MB / 512MB
CPU: 12%
Uptime: 5d 12h 30m
```

---

## Bot Management

### .restart

**Description**: Restart the bot

**Domain**: owner

**Cooldown**: 0s

**Example**:
> .restart

**Response**:
```
🔄 Restarting bot...
```

---

### .update

**Description**: Update bot from git

**Domain**: owner

**Cooldown**: 60s

**Example**:
> .update

**Response**:
```
📦 Checking for updates...
✓ Already up to date
```

---

### .backup

**Description**: Create database backup

**Domain**: owner

**Cooldown**: 30s

**Example**:
> .backup

**Response**:
```
💾 Backup created!
File: backups/vaniabot_backup_20240101.db
```

---

### .logs

**Description**: View recent logs

**Domain**: owner

**Cooldown**: 5s

**Parameters**:
- `lines` (optional): Number of lines (default: 20)

**Example**:
> .logs 50

---

## SubBot Management

### .subbot crear

**Description**: Create new SubBot

**Domain**: owner/subbot

**Cooldown**: 30s

**Parameters**:
- `name` (required): Bot name

**Example**:
> .subbot crear MyBot

**Response**:
```
✅ SubBot created: MyBot
ID: bot_001
```

---

### .subbot lista

**Description**: List all SubBots

**Domain**: owner/subbot

**Cooldown**: 5s

**Example**:
> .subbot lista

**Response**:
```
🤖 SubBots (3)

[1] MyBot - @bot1 - Running
[2] TestBot - @bot2 - Stopped
[3] SupportBot - @bot3 - Running
```

---

### .subbot iniciar

**Description**: Start a SubBot

**Domain**: owner/subbot

**Cooldown**: 30s

**Parameters**:
- `id` (required): Bot ID

**Example**:
> .subbot iniciar bot_002

---

### .subbot detener

**Description**: Stop a SubBot

**Domain**: owner/subbot

**Cooldown**: 10s

**Parameters**:
- `id` (required): Bot ID

**Example**:
> .subbot detener bot_002

---

### .subbot usar

**Description**: Switch to SubBot context

**Domain**: owner/subbot

**Cooldown**: 5s

**Parameters**:
- `id` (required): Bot ID

**Example**:
> .subbot usar bot_002

---

## Group Management

### .autoadmin

**Description**: Auto-promote bot in groups

**Domain**: owner

**Cooldown**: 5s

**Example**:
> .autoadmin on

**Response**:
```
✅ Auto-admin enabled
Bot will promote itself in all groups
```

---

### .nsfw

**Description**: Toggle NSFW commands

**Domain**: owner

**Cooldown**: 3s

**Example**:
> .nsfw on

---

## System

### .speedtest

**Description**: Run internet speed test

**Domain**: owner

**Cooldown**: 30s

**Example**:
> .speedtest

**Response**:
```
📶 Speed Test
Download: 85.2 Mbps
Upload: 42.1 Mbps
Ping: 15ms
```

---

### .eval

**Description**: Execute JavaScript code

**Domain**: owner

**⚠️ DANGER**: Only for developers

**Example**:
> .eval 2+2

---

### .exec

**Description**: Execute shell command

**Domain**: owner

**⚠️ DANGER**: Only for developers

**Example**:
> .exec ls -la

---

## Related Pages

- [SubBot Services](../Services/SubBot-Services.md)
- [System Services](../Services/System-Services.md)
- [Installation](../Getting-Started/Installation.md)