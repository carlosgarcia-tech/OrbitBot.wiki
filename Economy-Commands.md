# Economy Commands

Commands for the in-game economy system: daily rewards, work, shop, bank, casino.

---

## Daily Rewards

### .daily

**Description**: Claim daily reward

**Domain**: economy

**Cooldown**: 24h (resets daily)

**Example**:
> .daily

**Response**:
```
💰 Daily reward claimed!
+500 XP
+100 coins
Streak: 5 days
```

**Rewards**:
| Day | Coins | XP |
|-----|-------|-----|
| 1-7 | 100 | 50 |
| 8-14 | 200 | 100 |
| 15-30 | 500 | 250 |
| 31+ | 1000 | 500 |

---

### .weekly

**Description**: Claim weekly reward

**Domain**: economy

**Cooldown**: 7 days

**Example**:
> .weekly

**Response**:
```
🎁 Weekly reward claimed!
+2000 XP
+500 coins
```

---

### .monthly

**Description**: Claim monthly reward

**Domain**: economy

**Cooldown**: 30 days

**Example**:
> .monthly

---

## Work Commands

### .work

**Description**: Work to earn money

**Domain**: economy

**Cooldown**: 5 minutes

**Example**:
> .work

**Response**:
```
💼 You worked as a developer
+50-150 coins
+10-30 XP
```

**Jobs**:
| Job | Min | Max |
|-----|-----|-----|
| Developer | 80 | 200 |
| Chef | 50 | 150 |
| Driver | 40 | 120 |
| Teacher | 60 | 180 |

---

### .crime

**Description**: Commit crime for money (risk of fine)

**Domain**: economy

**Cooldown**: 10 minutes

**Example**:
> .crime

**Response (success)**:
```
🎰 You robbed a bank!
+500 coins
```

**Response (fail)**:
```
🚨 You were caught!
-200 coins fine
```

---

### .search

**Description**: Search for loose change

**Domain**: economy

**Cooldown**: 1 minute

**Example**:
> .search

**Response**:
```
🔍 You found some coins on the ground
+5-25 coins
```

---

## Balance Commands

### .balance

**Description**: Check wallet balance

**Domain**: economy

**Aliases**: `.bal`

**Cooldown**: 3s

**Example**:
> .balance

**Response**:
```
💰 Wallet
Coins: 1,250
Bank: 5,000
Total: 6,250
```

---

### .bank

**Description**: Check bank balance

**Domain**: economy

**Cooldown**: 3s

**Example**:
> .bank

**Response**:
```
🏦 Bank
Balance: 5,000
Limit: 50,000
```

---

### .deposit

**Description**: Deposit money to bank

**Domain**: economy

**Cooldown**: 3s

**Parameters**:
- `amount` (required): Amount to deposit (or "all")

**Example**:
> .deposit 1000

**Response**:
```
✅ Deposited 1,000 coins
Bank: 6,000
```

---

### .withdraw

**Description**: Withdraw money from bank

**Domain**: economy

**Cooldown**: 3s

**Parameters**:
- `amount` (required): Amount to withdraw

**Example**:
> .withdraw 500

---

### .pay

**Description**: Transfer money to another user

**Domain**: economy

**Cooldown**: 5s

**Parameters**:
- `user` (required): @user mention
- `amount` (required): Amount to transfer

**Example**:
> .pay @user 100

**Response**:
```
✅ Transfer complete
-100 coins (you)
+100 coins (@user)
```

---

## Shop Commands

### .shop

**Description**: View available items

**Domain**: economy

**Cooldown**: 5s

**Example**:
> .shop

**Response**```
🛒 Shop
1. Lucky Charm - 500 🪙
2. XP Boost (1h) - 300 🪙
3. Pet Egg - 1000 🪙
```

---

### .buy

**Description**: Buy an item from shop

**Domain**: economy

**Cooldown**: 3s

**Parameters**:
- `number` (required): Item number

**Example**:
> .buy 1

**Response**:
```
✅ Purchased Lucky Charm!
-500 coins
```

---

## Casino Commands

### .casino

**Description**: Bet on casino game

**Domain**: economy/game

**Cooldown**: 10s

**Parameters**:
- `amount` (required): Bet amount

**Example**:
> .casino 100

**Response**:
```
🎰 Casino Results:
🎲 Rolled: 7 (Lucky!)
💰 You won 300 coins!
```

**Win Multiplier**:
| Roll | Multiplier |
|------|------------|
| 2-5 | 0x (lose) |
| 6-8 | 1x (tie) |
| 9-12 | 2x |

---

### .lottery

**Description**: Buy lottery ticket

**Domain**: economy

**Cooldown**: 24h

**Example**:
> .lottery 10

**Response**:
```
🎟️ Lottery ticket purchased!
Number: 42
Cost: 10 coins
Draws in: 23:59
```

---

### .heist

**Description**: Rob the bank with team

**Domain**: economy

**Cooldown**: 1 hour

**Example**:
> .heist 1000

**Response**:
```
🏦 Heist started!
Stake: 1,000
Need 3 participants
Waiting...
```

---

## Games (Economy-based)

### .coinflip

**Description**: Bet on coin flip

**Domain**: game

**Cooldown**: 5s

**Parameters**:
- `choice` (required): "heads" or "tails"
- `amount` (required): Bet amount

**Example**:
> .coinflip heads 100

**Response**:
```
🪙 Heads!
You won 100 coins!
```

---

### .slots

**Description**: Slot machine game

**Domain**: game

**Cooldown**: 10s

**Parameters**:
- `amount` (required): Bet amount

**Example**:
> .slots 50

**Response**:
```
🎰 🍒🍋🔔
Win: 150 coins!
```

---

## Related Pages

- [Game Services](../Services/Game-Services.md)
- [Admin Commands](./Admin-Commands.md)
- [Utility Commands](./Utility-Commands.md)