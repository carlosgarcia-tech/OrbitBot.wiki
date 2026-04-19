# Media Commands

Commands for downloading media and creating stickers.

---

## Sticker Commands

### .sticker

**Description**: Convert image/video to sticker

**Domain**: media

**Aliases**: `.s`

**Cooldown**: 5s

**Usage**: Reply to image/video with `.sticker`

**Example**:
> .sticker

**Response**:
```
✅ Sticker created!
```

---

### .take

**Description**: Set sticker pack/author

**Domain**: media

**Cooldown**: 5s

**Parameters**:
- `pack/author` (required): Format: packname/author

**Example**:
> .take VaniaBot/Carlos

---

### .nota

**Description**: Create sticky note sticker

**Domain**: media

**Cooldown**: 5s

**Parameters**:
- `text` (required): Text for note

**Example**:
> .nota Hello World!

**Response**:
```
✅ Sticker created!
```

---

### .qc

**Description**: Quote card with profile picture

**Domain**: media

**Cooldown**: 5s

**Parameters**:
- `text` (required): Quote text

**Example**:
> .qc This is a quote

---

### .pat

**Description**: Pat sticker with text

**Domain**: media

**Cooldown**: 5s

**Parameters**:
- `text` (optional): Text

**Example**:
> .pat

---

## Download Commands

### .ytmp3

**Description**: Download audio from YouTube

**Domain**: media/download

**Cooldown**: 30s

**Parameters**:
- `url` or `search` (required): YouTube URL or search query

**Example**:
> .ytmp3 lofi hip hop

**Response**:
```
🎵 Downloading...
✅ Download complete!
📀 Lofi Hip Hop Radio.mp3
⏱️ 3:45 | 💾 4.2MB
```

---

### .ytmp4

**Description**: Download video from YouTube

**Domain**: media/download

**Cooldown**: 60s

**Parameters**:
- `url` or `search` (required): YouTube URL or search query

**Example**:
> .ytmp4 funny cats

---

### .tiktok

**Description**: Download TikTok video

**Domain**: media/download

**Cooldown**: 30s

**Parameters**:
- `url` (required): TikTok URL

**Example**:
> .tiktok https://tiktok.com/@user/video/123

**Response**:
```
📹 Downloading TikTok...
✅ Complete!
🖼️ No watermark
⏱️ 0:30 | 💾 2.5MB
```

---

### .instagram

**Description**: Download Instagram content

**Domain**: media/download

**Cooldown**: 30s

**Parameters**:
- `url` (required): Instagram URL

**Example**:
> .instagram https://instagram.com/p/xxxx/

**Supports**:
| Type | Support |
|------|---------|
| Reels | ✓ |
| Posts | ✓ |
| Stories | ✓ |

---

### .facebook

**Description**: Download Facebook video

**Domain**: media/download

**Cooldown**: 30s

**Parameters**:
- `url` (required): Facebook video URL

**Example**:
> .facebook https://facebook.com/watch?v=xxxx

---

### .twitter

**Description**: Download Twitter/X video

**Domain**: media/download

**Cooldown**: 30s

**Parameters**:
- `url` (required): Twitter URL

**Example**:
> .twitter https://twitter.com/user/status/xxxx

---

### .spotify

**Description**: Download Spotify track

**Domain**: media/download

**Cooldown**: 30s

**Parameters**:
- `query` (required): Track name or URL

**Example**:
> .spotify Blinding Lights

**Response**:
```
🎵 Downloading...
✅ Blinding Lights - The Weeknd
💾 3:20 | 🎵 320kbps
```

---

### .gitclone

**Description**: Download GitHub repo as ZIP

**Domain**: media/download

**Cooldown**: 60s

**Parameters**:
- `url` (required): GitHub repo URL

**Example**:
> .gitclone https://github.com/facebook/react

---

### .apk

**Description**: Search and download APK

**Domain**: media/download

**Cooldown**: 30s

**Parameters**:
- `name` (required): App name

**Example**:
> .apk whatsapp

---

## Image Processing

### .toanime

**Description**: Convert image to anime style

**Domain**: media

**Cooldown**: 30s

**Usage**: Reply to image with `.toanime`

**Example**:
> .toanime

**Response**:
```
🎨 Converting to anime style...
✅ Complete!
```

---

### .togif

**Description**: Convert video to GIF

**Domain**: media

**Cooldown**: 30s

**Usage**: Reply to video with `.togif`

**Example**:
> .togif

---

### .gitclone

**Description**: Clone GitHub repository

**Domain**: media

**Cooldown**: 60s

**Parameters**:
- `repo_url` (required): GitHub repository URL

**Example**:
> .gitclone https://github.com/user/repo

---

## Search Commands

### .githubsearch

**Description**: Search GitHub repositories

**Domain**: media

**Cooldown**: 10s

**Parameters**:
- `query` (required): Search query

**Example**:
> .githubsearch whatsapp bot

**Response**:
```
📂 Results for "whatsapp bot":
1. open-wa/wa-js - 2.3k ⭐
2. AdiwaXX/vaniabot - 1.2k ⭐
3. ...
```

---

## Related Pages

- [Download Services](../Services/Download-Services.md)
- [External Services](../Services/External-Services.md)
- [Utility Commands](./Utility-Commands.md)