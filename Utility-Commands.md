# Utility Commands

General utility commands: help, profile, levels, quiz, tools.

---

## Help & Info

### .help

**Description**: Show help or help for specific command

**Domain**: utility

**Aliases**: `.menu`, `.comandos`

**Cooldown**: 3s

**Parameters**:
- `command` (optional): Command name

**Example**:
> .help

**Example (specific)**:
> .help ban

**Response**:
```
📖 Help: .ban

Description: Ban a user from the group

Usage: .ban @user [reason]

Permissions:
- You: group admin
- Bot: admin
```

---

### .ping

**Description**: Check bot latency

**Domain**: utility

**Cooldown**: 3s

**Example**:
> .ping

**Response**:
```
🏓 Pong!
Latency: 145ms
```

---

### .status

**Description**: Show bot status

**Domain**: utility/system

**Cooldown**: 10s

**Example**:
> .status

**Response**:
```
📊 Bot Status
Uptime: 5d 12h 30m
Memory: 45%
Active groups: 23
Commands: 375
Version: 6.0.0
```

---

## User Profile

### .profile

**Description**: View user profile and stats

**Domain**: utility

**Aliases**: `.perfil`

**Cooldown**: 5s

**Parameters**:
- `user` (optional): @user mention

**Example**:
> .profile

**Response**:
```
👤 Profile: @user

💰 Economy
Coins: 1,250
Bank: 5,000

📊 Stats
Level: 15 (Veteran)
XP: 1,250/2,000
Commands: 234

🏆 Achievements (5)
• First Blood
• Lucky Day
• Worker
```

---

### .level

**Description**: Check user level

**Domain**: utility

**Cooldown**: 5s

**Parameters**:
- `user` (optional): @user mention

**Example**:
> .level

**Response**:
```
📈 Level: 15
XP: 1,250 / 2,000
Progress: ████████░░ 62%
Rank: Veteran
```

---

### .top

**Description**: Show group rankings

**Domain**: utility

**Aliases**: `.ranking`

**Cooldown**: 10s

**Parameters**:
- `type` (optional): money, level, xp

**Example**:
> .top money

**Response**:
```
🏆 Top Money - Group
1. @user1 - 50,000 🪙
2. @user2 - 35,000 🪙
3. @user3 - 22,500 🪙
```

---

### .inventory

**Description**: View user inventory

**Domain**: utility

**Aliases**: `.inv`

**Cooldown**: 5s

**Parameters**:
- `user` (optional): @user mention

**Example**:
> .inventory

**Response**:
```
🎒 Inventory
• Lucky Charm
• XP Boost x2
• Pet Egg x3
```

---

### .achievements

**Description**: View user achievements

**Domain**: utility

**Cooldown**: 5s

**Example**:
> .achievements

**Response**:
```
🏆 Achievements (5/20)

✅ First Blood - Win first battle
✅ Lucky Day - Win in casino
✅ Worker - Work 100 times
✅ Early Bird - Daily streak 7 days

🔒 Locked
• Millionaire - Have 1M coins
• Survivor - Win 50 battles
```

---

## Tools

### .calc

**Description**: Calculator

**Domain**: utility

**Cooldown**: 3s

**Parameters**:
- `expression` (required): Math expression

**Example**:
> .calc 2+2*10

**Response**:
```
🧮 2 + 2 * 10 = 22
```

---

### .qr

**Description**: Generate QR code

**Domain**: utility

**Cooldown**: 5s

**Parameters**:
- `text` (required): Text to encode

**Example**:
> .qr https://google.com

---

### .traducir

**Description**: Translate text

**Domain**: utility

**Aliases**: `.translate`

**Cooldown**: 5s

**Parameters**:
- `language` (required): Target language code
- `text` (required): Text to translate

**Example**:
> .traducir en Hello world

**Response**:
```
🌐 Translation (EN)
Hello world
```

---

### .moneda

**Description**: Currency converter

**Domain**: utility

**Cooldown**: 10s

**Parameters**:
- `amount` (required): Amount
- `from` (required): From currency (USD, EUR, etc.)
- `to` (required): To currency

**Example**:
> .moneda 10 USD to MXN

**Response**:
```
💱 Conversion
10 USD = 170.50 MXN
```

---

### .encuesta

**Description**: Create poll

**Domain**: utility

**Aliases**: `.poll`

**Cooldown**: 5s

**Parameters**:
- `question` (required): Poll question
- `options` (required): Options separated by |

**Example**:
> .encuesta "What's for lunch?" "Pizza|Burger|Salad"

---

### .recordatorio

**Description**: Set reminder

**Domain**: utility

**Aliases**: `.remind`

**Cooldown**: 3s

**Parameters**:
- `time` (required): Time (10m, 1h, 2d)
- `message` (required): Reminder message

**Example**:
> .recordatorio 30m Meeting

**Response**:
```
⏰ Reminder set for 30 minutes
```

---

### .temperatura

**Description**: Check weather

**Domain**: utility

**Cooldown**: 10s

**Parameters**:
- `city` (required): City name

**Example**:
> .temperatura Mexico City

**Response**:
```
🌤️ Weather - Mexico City
Temperature: 22°C
Humidity: 65%
Condition: Partly cloudy
```

---

## Quiz

### .quiz

**Description**: Start AI-powered quiz

**Domain**: utility/study

**Cooldown**: 10s

**Parameters**:
- `category` (optional): Category (science, history, sports, etc.)
- `questions` (optional): Number of questions (default: 5)

**Example**:
> .quiz science 10

**Response**```
📚 Quiz: Science (10 questions)

Q1: What is H2O?
A) Oxygen
B) Water ✓
C) Hydrogen
D) Carbon
```

---

### .quiz stop

**Description**: Stop current quiz

**Domain**: utility/study

**Cooldown**: 0s

**Example**:
> .quiz stop

---

### .quizstats

**Description**: View quiz statistics

**Domain**: utility/study

**Cooldown**: 5s

**Parameters**:
- `user` (optional): @user mention

**Example**:
> .quizstats

---

## AI Commands

### .ai

**Description**: Chat with AI

**Domain**: utility/ai

**Cooldown**: 5s

**Parameters**:
- `message` (required): Your message

**Example**:
> .ai What is the meaning of life?

**Response**:
```
🤖 [AI Response]
The meaning of life is a philosophical question...
```

---

### .aiclear

**Description**: Clear chat history with AI

**Domain**: utility/ai

**Cooldown**: 0s

**Example**:
> .aiclear

---

### .transcribe

**Description**: Transcribe voice message

**Domain**: utility/ai

**Cooldown**: 30s

**Usage**: Reply to voice message with `.transcribe`

**Example**:
> .transcribe

**Response**:
```
📝 Transcription:
"This is what I said in the voice message"
```

---

## Related Pages

- [External Services](../Services/External-Services.md)
- [Game Services](../Services/Game-Services.md)
- [Admin Commands](./Admin-Commands.md)