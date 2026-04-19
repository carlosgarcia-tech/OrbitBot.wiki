# Configuration

Environment variables and configuration options for VaniaBot.

---

## Environment Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `OWNERS` | Bot owner JID(s) | `5215512345678@c.us` |
| `GROQ_API_KEY` | Groq API key | `gsk_xxxx` |

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `BOT_NAME` | VaniaBot | Bot display name |
| `BOT_PREFIX` | `.` | Command prefix |
| `DB_TYPE` | sqlite | Database type (sqlite/mongodb) |
| `MONGODB_URI` | - | MongoDB connection URI |
| `USE_REDIS` | false | Enable Redis cache |
| `REDIS_URL` | redis://localhost:6379 | Redis connection URL |
| `NODE_ENV` | development | Environment mode |
| `TZ` | UTC | Timezone |
| `SESSION_PATH` | ./vaniasession | Session storage path |

---

## Getting Your Groq API Key

1. Go to [console.groq.com](https://console.groq.com/keys)
2. Create account or login
3. Click "Create Key"
4. Copy the key to `.env`

```env
GROQ_API_KEY=gsk_your_key_here
```

---

## Database Configuration

### SQLite (Default)

```env
DB_TYPE=sqlite
```

No additional configuration needed. Database stored in `storage/vaniabot.db`.

### MongoDB

```env
DB_TYPE=mongodb
MONGODB_URI=mongodb://localhost:27017/vaniabot
```

For remote MongoDB:
```env
MONGODB_URI=mongodb://user:password@host:27017/database
```

---

## Redis Configuration

For production with Redis cache:

```env
USE_REDIS=true
REDIS_URL=redis://redis:6379
```

Requires Redis in docker-compose or separate Redis server.

---

## Authentication

### Pairing Code (Recommended)

```env
USE_PAIRING_CODE=true
PHONE_NUMBER=+5215512345678
```

### QR Code

```env
USE_PAIRING_CODE=false
```

---

## Example .env File

```env
# Required
OWNERS=5215512345678@c.us
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx

# Bot Settings
BOT_NAME=VaniaBot
BOT_PREFIX=.

# Database
DB_TYPE=sqlite

# Authentication
USE_PAIRING_CODE=true
PHONE_NUMBER=+5215512345678

# Environment
NODE_ENV=production
TZ=America/Mexico_City
```

---

## Production .env

```env
# Required
OWNERS=5215512345678@c.us
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx

# Bot
BOT_NAME=VaniaBot
BOT_PREFIX=.

# Database
DB_TYPE=sqlite

# Redis
USE_REDIS=true
REDIS_URL=redis://redis:6379

# Auth
USE_PAIRING_CODE=true
PHONE_NUMBER=+5215512345678

# Production
NODE_ENV=production
TZ=America/Mexico_City
LOG_LEVEL=warn
CONSOLE_LOG=true
```

---

## Configuration Files

### .env Location

Place `.env` in project root:

```
VaniaBot/
├── .env           <-- Your config
├── package.json
├── vania.ts
└── src/
```

### Session Storage

Sessions stored in `vaniasession/` by default:

```
vaniasession/
├── creds.json
├── session.json
└── keys-@c.us/
```

---

## Environment-Specific Settings

### Development

```env
NODE_ENV=development
LOG_LEVEL=debug
CACHE_ENABLED=false
```

### Production

```env
NODE_ENV=production
LOG_LEVEL=warn
CACHE_ENABLED=true
CONSOLE_LOG=true
```

---

## Advanced Options

| Variable | Description | Default |
|----------|-------------|---------|
| `MAX_RECONNECT_ATTEMPTS` | Max reconnection tries | 10 |
| `AUTO_RECONNECT` | Auto-reconnect on disconnect | true |
| `CACHE_ENABLED` | Enable in-memory cache | true |
| `ANTI_SPAM` | Enable anti-spam | true |
| `MAX_MEDIA_SIZE` | Max media file size (bytes) | 52428800 (50MB) |

---

## Related Pages

- [Installation](./Installation.md)
- [Architecture Overview](../Architecture/Architecture-Overview.md)
- [Repositories](../Architecture/Repositories.md)