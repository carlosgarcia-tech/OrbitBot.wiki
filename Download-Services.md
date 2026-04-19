# Download Services

Services for downloading media from various platforms (YouTube, TikTok, Instagram, etc.).

## Overview

```mermaid
flowchart TB
    DS["DownloadService.ts<br/>Main interface"] --> Social["Social Media"]
    DS --> Music["Music"]
    DS --> Search["Search"]
    DS --> Infra["Infrastructure"]
    
    Social --> S1["YouTube"]
    Social --> S2["TikTok"]
    Social --> S3["Instagram"]
    Social --> S4["Twitter/X"]
    Social --> S5["Facebook"]
    Social --> S6["Pinterest"]
    
    Music --> M1["Spotify"]
    
    Search --> SE1["YT Search"]
    Search --> SE2["Web search"]
    
    Infra --> I1["Queue management"]
    Infra --> I2["Background worker"]

    style DS fill:#4caf50,stroke:#2e7d32,color:#fff
    style Social fill:#2196f3,stroke:#0b5e9e,color:#fff
    style Music fill:#9c27b0,stroke:#6a1b9a,color:#fff
    style Search fill:#ff9800,stroke:#e65100,color:#fff
    style Infra fill:#607d8b,stroke:#37474f,color:#fff
```

## Files

| File | Platform |
|------|---------|
| `YouTubeDownloader.ts` | YouTube |
| `TikTokDownloader.ts` | TikTok |
| `InstagramDownloader.ts` | Instagram |
| `TwitterDownloader.ts` | Twitter/X |
| `FacebookDownloader.ts` | Facebook |
| `SpotifyDownloader.ts` | Spotify |
| `PinterestDownloader.ts` | Pinterest |
| `YouTubeSearchService.ts` | YouTube Search |
| `WebSearchService.ts` | General web search |
| `DownloadQueueService.ts` | Queue management |
| `DownloadWorkerService.ts` | Background workers |

---

## DownloadService.ts

Unified download interface.

### Interface

```typescript
interface IDownloader {
  download(url: string, options: DownloadOptions): Promise<DownloadResult>
  search(query: string): Promise<SearchResult[]>
}
```

### Supported Platforms

```mermaid
gitGraph
    commit id: "YouTube: Video ✓, Audio ✓, Image -"
    commit id: "TikTok: Video ✓, Audio -, Image -"
    commit id: "Instagram: Video ✓, Audio -, Image ✓"
    commit id: "Twitter/X: Video ✓, Audio -, Image ✓"
    commit id: "Facebook: Video ✓, Audio -, Image -"
    commit id: "Spotify: Video -, Audio ✓, Image -"
    commit id: "Pinterest: Video -, Audio -, Image ✓"
```

---

## YouTubeDownloader.ts

YouTube download with yt-dlp.

### Usage

```typescript
import { youTubeDownloader } from '@/services/download/YouTubeDownloader.js'

// Video
const video = await youTubeDownloader.download(url, {
  quality: 'highest',
  format: 'mp4'
})

// Audio only
const audio = await youTubeDownloader.download(url, {
  format: 'mp3',
  quality: 'best'
})
```

### Options

| Option | Values | Default |
|--------|--------|---------|
| `quality` | `highest`, `lowest`, `720p`, `1080p` | `highest` |
| `format` | `mp4`, `mp3` | `mp4` |
| `duration` | `short` (< 3min), `long` | - |

### Output

```
temp/
├── video_123456789.mp4
├── audio_987654321.mp3
└── ...
```

---

## TikTokDownloader.ts

TikTok video downloader.

### Features

- No watermark
- Original quality
- Audio extraction

### Usage

```typescript
const result = await tikTokDownloader.download(url, {
  noWatermark: true,
  outputFormat: 'mp4'
})
```

| Option | Description |
|--------|-------------|
| `noWatermark` | Remove watermark |
| `outputFormat` | `mp4`, `mp3` |

### Response

```
✅ Video downloaded
📹 Duration: 0:30
💾 Size: 2.5MB
```

---

## InstagramDownloader.ts

Instagram content downloader.

### Supported Content

| Type | Command |
|------|---------|
| Reels | `.instagram` |
| Posts | `.instagram` |
| Stories | `.instagram` |
| Profile | (future) |

### Usage

```typescript
const result = await instagramDownloader.download(url, {
  type: 'reel' // or 'post', 'story'
})
```

---

## TwitterDownloader.ts

Twitter/X content downloader.

### Usage

```typescript
const result = await twitterDownloader.download(url, {
  includeImages: true,
  includeVideo: true
})
```

### Supported

| Content | Support |
|---------|---------|
| Video tweets | ✓ |
| Image tweets | ✓ |
| GIFs | ✓ |
| Quote tweets | Partial |

---

## FacebookDownloader.ts

Facebook video downloader.

### Usage

```typescript
const result = await facebookDownloader.download(url, {
  quality: 'hd',
  format: 'mp4'
})
```

---

## SpotifyDownloader.ts

Spotify track downloader.

### Usage

```typescript
import { spotifyDownloader } from '@/services/download/SpotifyDownloader.js'

// Track
const track = await spotifyDownloader.downloadTrack(spotifyUrl)

// Album
const album = await spotifyDownloader.downloadAlbum(spotifyUrl)

// Playlist
const playlist = await spotifyDownloader.downloadPlaylist(spotifyUrl)
```

### Output Formats

| Format | Quality |
|--------|--------|
| `mp3` | 320kbps |
| `flac` | Lossless |

---

## PinterestDownloader.ts

Pinterest image downloader.

### Usage

```typescript
const images = await pinterestDownloader.search('anime wallpaper', {
  count: 10
})
```

---

## YouTubeSearchService.ts

YouTube search without downloading.

### Usage

```typescript
const results = await youTubeSearch.search('lofi hip hop radio', {
  type: 'video',
  duration: 'long',
  count: 10
})
```

### Response Format

```typescript
interface SearchResult {
  id: string
  title: string
  channel: string
  duration: string
  views: string
  thumbnail: string
  url: string
}
```

---

## DownloadQueueService.ts

Manages download queue for rate limiting.

### Queue Configuration

```typescript
const queueConfig = {
  maxConcurrent: 3,
  maxPerMinute: 10,
  retryAttempts: 2,
  retryDelay: 5000
}
```

### Usage

```typescript
const queue = new DownloadQueueService()

// Add to queue
await queue.enqueue(() => downloader.download(url))

// Get status
const status = queue.getStatus()
```

---

## DownloadWorkerService.ts

Background worker for heavy downloads.

### Worker Process

Downloads run in Web Worker to avoid blocking main thread:

```typescript
// Main thread
worker.postMessage({ url, options })

// Worker
onmessage = async (event) => {
  const result = await download(event.data.url)
  postMessage(result)
}
```

---

## Rate Limits

| Platform | Max/min |
|----------|--------|
| YouTube | 10 |
| TikTok | 5 |
| Instagram | 5 |
| Twitter | 5 |
| Spotify | 10 |

---

## Related Pages

- [Media Commands](../Commands/Media-Commands.md)
- [External Services](./External-Services.md)