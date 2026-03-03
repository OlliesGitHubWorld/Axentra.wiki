<div align="center">

# 🎮 Commands

</div>

---

## Utility Commands

### /clear
Clears a player's inventory.

| | |
|---|---|
| **Usage** | `/clear [player]` |
| **Aliases** | `/c` |
| **Permission** | `Axentra.clear` |

**Examples:**
```
/clear
/clear OlliesOtherWorld
```

---

### /repair
Repairs the durability of the item in your main hand.

| | |
|---|---|
| **Usage** | `/repair` |
| **Aliases** | `/r` |
| **Permission** | `Axentra.repair` |

> **Note:** The item must be damaged and you must be holding an item.

---

## Staff Commands

### /kick
Kicks a player from the server with an optional reason.

| | |
|---|---|
| **Usage** | `/kick <player> [reason]` |
| **Permission** | `Axentra.kick` |

**Examples:**
```
/kick OlliesWorldYT
/kick OlliesWorldYT Breaking the rules
```

---

### /ban
Permanently bans a player from the server.

| | |
|---|---|
| **Usage** | `/ban <player> [reason]` |
| **Permission** | `Axentra.ban` |

**Examples:**
```
/ban OlliesWorldYT
/ban OlliesWorldYT Hacking
```

> **Note:** You can ban offline players too. Banned players will see the ban reason and appeal link when they try to join.

---

### /unban
Unbans a previously banned player.

| | |
|---|---|
| **Usage** | `/unban <player>` |
| **Permission** | `Axentra.unban` |

**Examples:**
```
/unban OlliesWorldYT
```

---

## Admin Commands

### /axentra
The main Axentra administration command.

| | |
|---|---|
| **Usage** | `/axentra <reload\|upgrade\|help\|information>` |
| **Aliases** | `/ax` |
| **Permission** | `Axentra.admin` |

| Subcommand | Description |
|---|---|
| `/axentra reload` | Reloads `config.yml` and `messages.yml` without restarting |
| `/axentra upgrade` | Checks GitHub for a newer version |
| `/axentra help` | Shows all commands and descriptions |
| `/axentra information` | Shows plugin, server and player information |