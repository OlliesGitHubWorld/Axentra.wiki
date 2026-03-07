<div align="center">

# 🔒 Permissions

</div>

---

## Permission Nodes

| Permission | Default | Description |
|---|---|---|
| `Axentra.admin` | OP | Access to `/axentra reload` and `/axentra upgrade` |
| `Axentra.clear` | OP | Allows the player to use `/clear` on themselves |
| `Axentra.clear.others` | OP | Allows the player to use `/clear` on other players |
| `Axentra.repair` | OP | Allows the player to use `/repair` |
| `Axentra.kick` | OP | Allows the player to use `/kick` |
| `Axentra.ban` | OP | Allows the player to use `/ban` |
| `Axentra.unban` | OP | Allows the player to use `/unban` |
| `Axentra.fly` | OP | Allows the player to use `/fly` on themselves |
| `Axentra.fly.others` | OP | Allows the player to use `/fly` on other players |

> **Note:** All permissions default to **OP only**. Use a permissions plugin like LuckPerms to grant them to other players or groups. `/help`, `/axentra help` and `/axentra information` are available to everyone without any permission.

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
/lp group admin permission set Axentra.clear.others true
/lp group admin permission set Axentra.repair true
/lp group admin permission set Axentra.kick true
/lp group admin permission set Axentra.ban true
/lp group admin permission set Axentra.unban true
/lp group admin permission set Axentra.fly true
/lp group admin permission set Axentra.fly.others true
```

---

## Recommended Setup

Here's a recommended permission setup for different staff ranks:

| Rank | Permissions |
|---|---|
| **Admin** | All permissions |
| **Moderator** | `Axentra.kick`, `Axentra.ban`, `Axentra.unban`, `Axentra.clear`, `Axentra.clear.others`, `Axentra.repair`, `Axentra.fly`, `Axentra.fly.others` |
| **Helper** | `Axentra.kick`, `Axentra.clear`, `Axentra.repair` |
| **Player** | No permissions needed |