# Troubleshooting

Common issues and solutions for VaniaBot.

---

## Installation Issues

### "Node.js version not supported"

**Solution**: Install Node.js 20+

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

---

### "Module not found" errors

**Solution**: Reinstall dependencies

```bash
rm -rf node_modules package-lock.json
npm install
```

---

### FFmpeg not found

**Solution**: Install FFmpeg

```bash
# Ubuntu/Debian
sudo apt install -y ffmpeg

# macOS
brew install ffmpeg
```

---

## Bot Issues

### Bot doesn't respond to commands

**Possible causes**:
1. Bot is not admin
2. Wrong prefix in `.env`
3. Bot disabled for group

**Solutions**:
1. Make bot admin in group
2. Check `BOT_PREFIX` in `.env` (default: `.`)
3. Use `.vaniatoggle on` to enable

---

### "Session not found" error

**Solution**: Delete session folder

```bash
rm -rf vaniasession/*
npm start
```

Then scan QR code again.

---

### Bot disconnects frequently

**Solutions**:
1. Check internet connection
2. Increase `MAX_RECONNECT_ATTEMPTS` in `.env`
3. Use Redis for caching
4. Check server resources

```env
MAX_RECONNECT_ATTEMPTS=20
USE_REDIS=true
```

---

## Database Issues

### SQLite error "database is locked"

**Solution**: Only one process can write at a time. Ensure no other processes are using the database.

---

### Migration errors

**Solution**: Reset database

```bash
rm storage/vaniabot.db
npm start
```

⚠️ This will delete all data.

---

## Media Download Issues

### YouTube download fails

**Solution**: Upgrade yt-dlp

```bash
pip3 install --upgrade yt-dlp
```

---

### "FFmpeg not found" when creating stickers

**Solution**: Install FFmpeg and ensure it's in PATH

```bash
which ffmpeg  # Should return path
```

---

## Performance Issues

### High memory usage

**Solutions**:
1. Enable Redis cache
2. Reduce cache TTL
3. Use smaller Instance count

---

### Slow command response

**Solutions**:
1. Use Redis cache
2. Check database for large data
3. Restart bot to clear memory

---

## Error Messages

### "Not a group"

Some commands only work in groups.

### "Bot needs admin"

Make bot group admin for:
- Deleting messages
- Kicking users
- Promoting users

### "You need admin"

Only group admins can use moderation commands.

---

## Getting Help

1. Check logs: `docker-compose logs -f`
2. Run in debug mode: `LOG_LEVEL=debug npm run dev`
3. [Open GitHub Issue](https://github.com/CARLOSGRCIAGRCIA/VaniaBot/issues)

---

## Related Pages

- [Installation](../Getting-Started/Installation.md)
- [Configuration](../Getting-Started/Configuration.md)
- [Home](../Getting-Started/Home.md)