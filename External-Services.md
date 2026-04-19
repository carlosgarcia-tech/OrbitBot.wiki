# External Services

Services for external API integrations including AI providers, Circuit Breaker pattern, and image processing.

## Overview

```mermaid
flowchart TD
    subgraph External ["External Services"]
        direction TB
        
        AI["AIService.ts<br/><small>Main AI interface</small>"]
        
        subgraph AIProviders ["AI Providers"]
            Fallback["AIFallbackChain.ts<br/><small>Provider fallback</small>"]
            ProviderInterface["AIProvider.ts<br/><small>Provider interface</small>"]
            Groq["GroqProvider.ts<br/><small>Groq AI</small>"]
            Gemini["GeminiProvider.ts<br/><small>Google Gemini</small>"]
            Ollama["OllamaProvider.ts<br/><small>Local Ollama</small>"]
        end
        
        subgraph Media ["Media Services"]
            Canvas["CanvasService.ts<br/><small>Canvas rendering</small>"]
            Image["ImageService.ts<br/><small>Image processing</small>"]
            Delirius["DeliriusService.ts<br/><small>Delirius API</small>"]
            TTS["TTSService.ts<br/><small>Text-to-speech</small>"]
        end
        
        subgraph Data ["Data Services"]
            Weather["WeatherService.ts<br/><small>Weather data</small>"]
            News["NewsService.ts<br/><small>News fetch</small>"]
        end
        
        AI --> AIProviders
        AI --> Media
        AI --> Data
    end

    style External fill:#1a237e,stroke:#283593,color:#eee
    style AIProviders fill:#311b92,stroke:#4527a0
    style Media fill:#004d40,stroke:#00695c
    style Data fill:#e65100,stroke:#ef6c00
```

## Files

| File | Purpose |
|------|---------|
| `AIService.ts` | Main AI interface |
| `AIFallbackChain.ts` | Provider failover |
| `AIProvider.ts` | Provider interface |
| `GroqProvider.ts` | Groq (LLaMA 3, Whisper) |
| `GeminiProvider.ts` | Google Gemini |
| `OllamaProvider.ts` | Local AI |
| `CanvasService.ts` | Canvas rendering |
| `ImageService.ts` | Image processing |
| `DeliriusService.ts` | Anime API |
| `TTSService.ts` | Text-to-speech |
| `WeatherService.ts` | Weather data |
| `NewsService.ts` | News fetching |

---

## AIService.ts

Main AI service integrating multiple providers.

### Usage

```typescript
import { aiService } from '@/services/external/AIService.js'

// Chat with context
const response = await aiService.chat(userJid, message)

// Transcribe audio
const transcript = await aiService.transcribe(audioBuffer)

// Generate with specific model
const response = await aiService.generate(prompt, { model: 'llama-3-70b' })
```

### Supported Models

| Model | Provider | Context | Use Case |
|-------|----------|---------|---------|
| `llama-3-70b` | Groq | 8K | General chat |
| `llama-3-8b` | Groq | 8K | Fast responses |
| `whisper-large-v3` | Groq | - | Transcription |
| `gemini-pro` | Gemini | 32K | Complex reasoning |
| `llama-3` | Ollama | Configurable | Private/local |

---

## Circuit Breaker Pattern

The `AIFallbackChain.ts` implements Circuit Breaker to handle provider failures.

### States

```mermaid
flowchart LR
    A["CLOSED<br/>(normal)"] -->|5 failures| B["OPEN<br/>(blocked)"]
    B -->|2 successes| C["HALF_OPEN<br/>(testing)"]
    C -->|success| A
    C -->|failure| B
    
    style A fill:#4caf50,stroke:#2e7d32,color:#fff
    style B fill:#f44336,stroke:#c62828,color:#fff
    style C fill:#ff9800,stroke:#e65100,color:#fff
```

### Configuration

```typescript
const circuitConfig = {
  failureThreshold: 5,      // Open after 5 failures
  successThreshold: 2,        // Close after 2 successes
  timeout: 30000,          // Try again after 30s
  monitoringPeriod: 60000    // Monitor window
}
```

### Failure Tracking

| Metric | Value |
|--------|-------|
| Failure threshold | 5 |
| Success threshold | 2 |
| Timeout | 30s |

### Flow

```
1. Attempt request
2. Success → reset failures
3. Failure → increment failures
4. If failures >= threshold → OPEN
5. In OPEN state → fail fast
6. After timeout → HALF_OPEN
7. Success in HALF_OPEN → CLOSED
8. Failure in HALF_OPEN → OPEN
```

---

## AIFallbackChain.ts

Manages provider fallback chain.

### Chain Priority

```
1. Groq (primary)
2. Gemini (secondary)
3. Ollama (tertiary/local)
4. Keyword fallback (last resort)
```

### Keyword Fallback

When all providers fail, returns keyword-based responses:

```typescript
const keywordFallback = {
  'hola': '¡Hola! ¿En qué puedo ayudarte?',
  'ayuda': 'Puedo ayudarte con...',
  // ...
}
```

---

## GroqProvider.ts

Groq AI provider integration.

### Configuration

```env
GROQ_API_KEY=gsk_xxxxxxxx
```

### Models

| Model | Context | Output |
|-------|---------|-------|
| `llama-3-70b-versatile` | 8K | Fast, smart |
| `llama-3-8b-8192` | 8K | Fast, smaller |
| `mixtral-8x7b-32768` | 32K | Large context |

### Whisper (Transcription)

```typescript
const transcript = await groqProvider.transcribe(audioBuffer, {
  language: 'es',
  response_format: 'text'
})
```

| Format | Description |
|--------|-------------|
| `text` | Plain text |
| `json` | With timestamps |
| `vtt` | WebVTT |
| `srt` | SubRip |

---

## GeminiProvider.ts

Google Gemini integration.

### Configuration

```env
GEMINI_API_KEY=AIzaSy...
```

### Models

| Model | Context | Output |
|-------|---------|-------|
| `gemini-pro` | 32K | Balanced |
| `gemini-pro-vision` | 32K | Images |

### Usage

```typescript
const response = await geminiProvider.chat([
  { role: 'user', content: message }
])
```

---

## OllamaProvider.ts

Local Ollama integration.

### Configuration

```env
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama3
```

### Usage

```typescript
const response = await ollamaProvider.chat([
  { role: 'user', content: message }
])
```

### Local Benefits

- No API costs
- Privacy (data stays local)
- Offline capability

---

## CanvasService.ts

Canvas-based image generation.

### Usage

```typescript
import { canvasService } from '@/services/external/CanvasService.js'

// Generate profile card
const image = await canvasService.generateProfileCard(user, {
  theme: 'dark',
  badge: 'elite'
})
```

### Templates

| Template | Use |
|-----------|-----|
| `profile-card` | User profile |
| `rank-card` | Rankings |
| `welcome` | Welcome images |
| `achievement` | Achievement awards |

---

## ImageService.ts

Image processing and AI conversion.

### Features

- **ToAnime**: Convert real images to anime style
- **Upscale**: AI image enhancement
- **Background removal**: Remove image backgrounds

### Usage

```typescript
// ToAnime
const animeImage = await imageService.toAnime(inputBuffer)

// Upscale
const enhanced = await imageService.upscale(inputBuffer, 4)
```

---

## TTSService.ts

Text-to-speech service.

### Providers

| Provider | Quality | Languages |
|----------|---------|-----------|
| `gtts` | Medium | All |
| `google` | High | All |

### Usage

```typescript
const audio = await ttsService.synthesize('Hola mundo', {
  lang: 'es',
  speed: 1.0
})
```

---

## DeliriusService.ts

Anime database API integration.

### Endpoints

| Endpoint | Description |
|----------|-------------|
| `anime/info` | Anime details |
| `anime/search` | Search anime |
| `manga/search` | Search manga |
| `character/search` | Search characters |
| `images` | Anime images |

### Usage

```typescript
const animeInfo = await deliriusService.getAnimeInfo('One Piece')
const images = await deliriusService.getAnimeImages('sad')
```

---

## Related Pages

- [Moderation Services](./Moderation-Services.md)
- [System Services](./System-Services.md)
- [Media Commands](../Commands/Media-Commands.md)