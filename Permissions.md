<div align="center">

# 🔒 Permissions

</div>

---

## Permission Nodes

| Permission | Default | Description |
|---|---|---|
| `Axentra.admin` | OP | Access to all `/axentra` subcommands |
| `Axentra.clear` | OP | Allows the player to use `/clear` |
| `Axentra.repair` | OP | Allows the player to use `/repair` |
| `Axentra.kick` | OP | Allows the player to kick others |
| `Axentra.ban` | OP | Allows the player to ban others |
| `Axentra.unban` | OP | Allows the player to unban others |

> **Note:** All permissions default to **OP only**. Use a permissions plugin like LuckPerms to grant them to other players or groups.

---

## Setting Permissions with LuckPerms

**Grant a permission to a player:**
```
/lp user <player> permission set Axentra.clear true
```

**Grant a permission to a group:**
```
/lp group <group> permission set Axentra.clear true
```

**Grant all Axentra permissions to a group:**
```
/lp group admin permission set Axentra.admin true
/lp group admin permission set Axentra.clear true
/lp group admin permission set Axentra.repair true
/lp group admin permission set Axentra.kick true
/lp group admin permission set Axentra.ban true
/lp group admin permission set Axentra.unban true
```

---

## Recommended Setup

Here's a recommended permission setup for different staff ranks:

| Rank | Permissions |
|---|---|
| **Admin** | All permissions |
| **Moderator** | `Axentra.kick`, `Axentra.ban`, `Axentra.unban`, `Axentra.clear`, `Axentra.repair` |
| **Helper** | `Axentra.kick`, `Axentra.clear` |
