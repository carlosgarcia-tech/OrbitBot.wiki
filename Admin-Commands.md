# Admin Commands

Group moderation commands. Requires bot admin for most actions.

---

## Ban Commands

### .ban

**Description**: Ban a user from the group

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Permissions Required**:
- User: group admin
- Bot: admin (to delete messages)

**Parameters**:
- `user` (required): @user mention or JID
- `reason` (optional): Ban reason

**Example**:
> .ban @user spam

**Response**:
```
✅ @user has been banned
Reason: spam
```

---

### .unban

**Description**: Remove ban from user

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Parameters**:
- `user` (required): @user mention or JID

**Example**:
> .unban @user

**Response**:
```
✅ User unbanned
```

---

## Kick Commands

### .kick

**Description**: Remove user from group (not banned)

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Permissions Required**:
- User: group admin
- Bot: admin

**Parameters**:
- `user` (required): @user mention or JID
- `reason` (optional): Kick reason

**Example**:
> .kick @user

**Response**:
```
👋 @user was removed from the group
```

---

## Mute Commands

### .mute

**Description**: Temporarily mute a user

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 5s

**Permissions Required**:
- User: group admin
- Bot: admin

**Parameters**:
- `user` (required): @user mention
- `duration` (required): Time (5m, 30m, 1h, 1d, perm)
- `reason` (optional): Mute reason

**Duration Options**:
| Code | Duration |
|------|----------|
| `5m` | 5 minutes |
| `30m` | 30 minutes |
| `1h` | 1 hour |
| `1d` | 1 day |
| `perm` | Permanent |

**Example**:
> .mute @user 1h spam

**Response**:
```
🔇 @user muted for 1 hour
Reason: spam
```

---

### .unmute

**Description**: Remove mute from user

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Parameters**:
- `user` (required): @user mention

**Example**:
> .unmute @user

**Response**:
```
🔊 @user unmuted
```

---

### .mutelist

**Description**: List all muted users in group

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 5s

**Example**:
> .mutelist

**Response**:
```
🔇 Muted Users (2):
1. @user1 - 30m remaining
2. @user2 - perm
```

---

## Warn Commands

### .warn

**Description**: Warn a user (3 warns = auto kick)

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Parameters**:
- `user` (required): @user mention
- `reason` (optional): Warning reason

**Example**:
> .warn @user no spam

**Response**:
```
⚠️ @user warned (1/3)
Reason: no spam
```

---

## Admin Commands

### .promote

**Description**: Make user group admin

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Permissions Required**:
- User: group owner
- Bot: admin

**Parameters**:
- `user` (required): @user mention

**Example**:
> .promote @user

**Response**:
```
✅ @user is now admin
```

---

### .demote

**Description**: Remove admin from user

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Parameters**:
- `user` (required): @user mention

**Example**:
> .demote @user

**Response**:
```
👌 @user is no longer admin
```

---

## Group Commands

### .welcome

**Description**: Configure welcome message

**Domain**: admin/system

**Aliases**: -

**Cooldown**: 5s

**Subcommands**:
| Subcommand | Description |
|------------|-------------|
| `on` | Enable welcome |
| `off` | Disable welcome |
| `set <message>` | Set custom message |
| `test` | Test welcome message |
| `reset` | Reset to default |

**Variables**:
| Variable | Description |
|----------|-------------|
| `{user}` | User mention |
| `{name}` | User name |
| `{group}` | Group name |
| `{count}` | Member count |

**Example**:
> .welcome on

**Example with custom message**:
> .welcome set Welcome {user} to {group}!

**Response**:
```
✅ Welcome enabled
```

---

### .goodbye

**Description**: Configure goodbye message

**Domain**: admin/system

**Aliases**: -

**Cooldown**: 5s

**Subcommands**:
- `on` - Enable
- `off` - Disable
- `set <message>` - Custom message
- `test` - Test

**Example**:
> .goodbye set Goodbye {user}, we'll miss you!

---

### .antispam

**Description**: Enable/disable anti-spam

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Parameters**:
- `on` or `off`

**Example**:
> .antispam on

**Response**:
```
🛡️ Anti-spam enabled
```

---

### .antilink

**Description**: Enable/disable link prevention

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Parameters**:
- `on` or `off`

**Example**:
> .antilarab on

---

### .antiarab

**Description**: Enable/disable Arabic filter

**Domain**: admin/moderation

**Aliases**: -

**Cooldown**: 3s

**Example**:
> .antiarab on

---

### .link

**Description**: Get group invite link

**Domain**: admin/group

**Aliases**: -

**Cooldown**: 5s

**Example**:
> .link

**Response**:
```
🔗 Group link:
https://chat.whatsapp.com/xxxxxxxxxxxx
```

---

### .invite

**Description**: Send invite to a number

**Domain**: admin/group

**Aliases**: -

**Cooldown**: 5s

**Parameters**:
- `number` (required): Phone number with country code

**Example**:
> .invite +5215512345678

---

### .add

**Description**: Add user directly to group

**Domain**: admin/group

**Aliases**: -

**Cooldown**: 5s

**Permissions**:
- Bot: admin

**Parameters**:
- `number` (required): Phone number

**Example**:
> .add +5215512345678

---

### .fantasmas

**Description**: List inactive users (no messages in 30 days)

**Domain**: admin/group

**Aliases**: -

**Cooldown**: 10s

**Example**:
> .fantasmas

**Response**:
```
👻 Inactive users (5):
1. @user1 - 45 days
2. @user2 - 32 days
```

---

### .kickfantasmas

**Description**: Kick all inactive users

**Domain**: admin/group

**Aliases**: -

**Cooldown**: 30s

**Example**:
> .kickfantasmas

---

## Related Pages

- [Moderation Services](../Services/Moderation-Services.md)
- [Moderation Middleware](../Architecture/Middlewares.md)
- [Economy Commands](./Economy-Commands.md)