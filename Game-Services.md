# Game Services

Services for game features: listas, freefire, economy, RPG, and quiz.

## Overview

```mermaid
mindmap
  root((Game Services))
    Economy Services
      ShopService.ts
        Shop items
      BlackMarketService.ts
        Black market
      LoanService.ts
        Loans
    RPG Services
      CombatService.ts
        Battles
      CraftService.ts
        Crafting
      PetService.ts
        Pets
      QuestService.ts
        Quests
      ItemService.ts
        Items
      AchievementService.ts
        Achievements
      TradeService.ts
        Trading
    Game Services
      ListaManager.ts
        Listas
      FreeFireService.ts
        FreeFire
    Study Services
      QuizService.ts
        Quiz system
      QuestionGenerator.ts
        AI questions
      DifficultyEngine.ts
        Adaptive difficulty
      AnswerValidator.ts
        Answer check
```

---

## Economy Services

### ShopService.ts

In-game shop system.

#### Items

| Category | Items |
|----------|-------|
| Tools | Pickaxe, Fishing Rod |
| Pets | Cat, Dog, Dragon |
| Boosts | XP Boost, Money Boost |
| Cosmetics | Badge, Title |

#### Usage

```typescript
const shop = new ShopService()
const items = shop.getItems()
const item = shop.buyItem(userJid, itemId)
```

---

### BlackMarketService.ts

Black market with random items and prices.

#### Features

- Random item generation
- Dynamic pricing
- Limited stock
- Time-limited offers

---

### LoanService.ts

In-game loans.

#### Terms

| Level | Max Loan | Interest |
|-------|----------|----------|
| 1 | 1000 | 10% |
| 5 | 5000 | 8% |
| 10 | 20000 | 5% |
| 20+ | 100000 | 2% |

---

## RPG Services

### CombatService.ts

Turn-based combat system.

#### Mechanics

```typescript
// Player attacks
const damage = player.attack() - enemy.defense
enemy.hp -= damage

// Enemy attacks back
const enemyDamage = enemy.attack() - player.defense
player.hp -= enemyDamage

// First to 0 HP loses
```

#### Stats

| Stat | Description |
|------|-------------|
| HP | Health points |
| ATK | Attack power |
| DEF | Defense |
| SPD | Speed |

---

### CraftService.ts

Crafting system.

#### Recipes

```typescript
const recipe = {
  name: 'Iron Sword',
  materials: {
    iron: 5,
    wood: 2
  },
  result: 'iron_sword'
}
```

---

### PetService.ts

Pet companion system.

#### Pet Types

| Type | Rarity | Bonus |
|------|--------|-------|
| Cat | Common | +5% money |
| Dog | Uncommon | +10% XP |
| Dragon | Legendary | +25% all |

#### Commands

```
.rpg pet adopt <type>
.rpg pet train
.rpg pet info
```

---

### QuestService.ts

Quest system with daily/weekly quests.

#### Quest Types

| Type | Reset | XP | Money |
|------|-------|-----|-------|
| Daily | 24h | 100 | 500 |
| Weekly | 7d | 500 | 2500 |

---

### AchievementService.ts

Achievement system.

#### Achievements

| Achievement | Requirement | Reward |
|-------------|-------------|--------|
| First Blood | First win | 100 XP |
| Rich | 100K money | 500 XP |
| Survivor | 10 battles | Title |

---

## Game Services

### ListaManager.ts

Interactive list system for football/sports.

#### List Types

| Type | Command | Description |
|------|---------|-------------|
| CLK | `.clk` | Champions League |
| VV2 | `.vv2` | Champions V2 |
| Cuadrilatero | `.cuadrilatero` | 4-team bracket |
| Trilatero | `.trilatero` | 3-team bracket |
| Hexagonal | `.hexagonal` | 6-team bracket |

#### Usage

```
.lista 20:00 clk
```

Creates a list for a match at 20:00.

---

### FreeFireService.ts

Free Fire tournament system.

#### Features

- Tournament registration
- Match scheduling
- Statistics tracking
- Leaderboards

#### Commands

```
.freefire crear <name> <entry>
.freefire join <id>
.freefire iniciar <id>
.freefire top
```

---

## Study Services

### QuizService.ts

AI-powered quiz with adaptive difficulty.

#### Features

- AI question generation
- Adaptive difficulty
- Category selection
- Statistics tracking

#### Difficulty Levels

| Level | Question Type |
|-------|---------------|
| 1 | Simple facts |
| 2 | Multiple choice |
| 3 | Reasoning |
| 4 | Complex |
| 5 | Expert |

#### Usage

```
.quiz
.quiz sports 10
.quiz stop
.quiz top
```

---

## Related Pages

- [Admin Commands](../Commands/Admin-Commands.md)
- [Economy Commands](../Commands/Economy-Commands.md)
- [Media Commands](../Commands/Media-Commands.md)