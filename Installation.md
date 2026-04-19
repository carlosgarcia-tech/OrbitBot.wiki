# Installation

This guide covers all installation methods for VaniaBot.

---

## Quick Install (Recommended)

The official bash script automates the entire installation process.

```bash
curl -fsSL https://gist.githubusercontent.com/CARLOSGRCIAGRCIA/f94438ffa4dbdca2011771238def3532/raw/VaniaBot.sh | bash -s <version>
```

### Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `version` | Version to install | `6.0.0`, `latest` |

### What the Script Does

1. Installs Node.js 20+
2. Installs FFmpeg and system dependencies
3. Clones the repository
4. Installs npm dependencies
5. Creates `.env` with required variables
6. Starts bot with pairing code

---

## Docker Installation

### Prerequisites

- Docker 20.10+
- Docker Compose 2.0+

### Steps

```bash
# 1. Clone repository
git clone https://github.com/CARLOSGRCIAGRCIA/VaniaBot.git
cd VaniaBot

# 2. Create directories
mkdir -p vaniasession subbots data temp

# 3. Copy environment file
cp .env.example .env

# 4. Edit configuration
nano .env

# 5. Start with Docker Compose
docker-compose up -d

# 6. View logs
docker-compose logs -f
```

### Docker Compose Services

| Service | Description |
|---------|-------------|
| `vaniabot` | Main bot container |
| `redis` | Cache service (optional) |

### Persistences

| Volume | Path | Description |
|--------|------|-------------|
| `vaniabot_session` | `./vaniasession` | WhatsApp session |
| `vaniabot_subbots` | `./subbots` | SubBot sessions |
| `vaniabot_database` | `./data` | SQLite database |

---

## Local Installation

### Prerequisites

| Dependency | Version | Purpose |
|------------|---------|---------|
| Node.js | 20+ | Runtime |
| Git | Any | Clone repo |
| FFmpeg | Any | Media processing |
| Python | 3.8+ | yt-dlp |

### Steps

```bash
# 1. Install Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# 2. Install system dependencies
sudo apt install -y git ffmpeg python3 python3-pip build-essential

# 3. Install yt-dlp
pip3 install yt-dlp

# 4. Clone repository
git clone https://github.com/CARLOSGRCIAGRCIA/VaniaBot.git
cd VaniaBot

# 5. Install dependencies
npm install

# 6. Copy environment file
cp .env.example .env

# 7. Edit configuration
nano .env

# 8. Run in development
npm run dev

# OR run normally
npm start
```

---

## Running the Bot

### Development Mode

```bash
npm run dev
```

- Hot reload on changes
- More verbose logging
- Auto-restart on crash

### Production Mode

```bash
npm start
```

### Pairing Code

```bash
npm run code
```

Shows a 6-digit code to enter on WhatsApp.

---

## First Run Setup

### 1. Configure Environment

Edit `.env` with your settings (see [Configuration](./Configuration.md))

### 2. Start Bot

```bash
npm start
```

### 3. Authenticate

**Option A: Pairing Code**
- Enter phone number when prompted
- Enter 6-digit code on WhatsApp

**Option B: QR Code**
- Scan QR code with WhatsApp

### 4. Verify

Send `.ping` to verify bot is working

---

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 1GB | 2GB |
| CPU | 1 core | 2 cores |
| Storage | 5GB | 10GB |

### Supported OS

| OS | Support |
|----|--------|
| Ubuntu 20.04+ | ✓ |
| Debian 11+ | ✓ |
| CentOS 8+ | ✓ |
| macOS | ✓ |
| Windows (WSL) | ✓ |

---

## Troubleshooting

See [Troubleshooting](../Guides/Troubleshooting.md) for common issues.

---

## Related Pages

- [Configuration](./Configuration.md)
- [Architecture Overview](../Architecture/Architecture-Overview.md)