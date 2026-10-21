                                                                                                                                                                                                                                   
  <div align="center">                                                                                                                                                                                                                  
                                                                                                                                                                                                                                        
  # 🎮 Commands                                                                                                                                                                                                                         
                                                                                                                                                                                                                                        
  </div>          

  ---

  ## Chat Commands

  ### /broadcast
  Sends a broadcast message to all players on the server.

  | | |
  |---|---|
  | **Usage** | `/broadcast <message>` |
  | **Aliases** | `/bc` |
  | **Permission** | `Axentra.broadcast` |

  **Examples:**
  /broadcast Server restarting in 5 minutes!
  /bc Welcome to the server!

  ---

  ### /clearchat
  Clears the chat for all non-staff players by sending 100 blank lines.

  | | |
  |---|---|
  | **Usage** | `/clearchat` |
  | **Aliases** | `/cc` |
  | **Permission** | `Axentra.clearchat` |
  | **Permission (bypass)** | `Axentra.clearchat.bypass` |

  > **Note:** Players with `Axentra.clearchat.bypass` will not have their chat cleared.

  ---

  ### /mutechat
  Toggles global chat mute. When enabled, non-staff players cannot send chat messages.

  | | |
  |---|---|
  | **Usage** | `/mutechat` |
  | **Aliases** | `/mc` |
  | **Permission** | `Axentra.mutechat` |
  | **Permission (bypass)** | `Axentra.mutechat.bypass` |

  > **Note:** Players with `Axentra.mutechat.bypass` can still chat when chat is muted.

  ---

  ### /slowchat
  Toggles slow chat mode with a configurable cooldown between messages.

  | | |
  |---|---|
  | **Usage** | `/slowchat [seconds|off]` |
  | **Aliases** | `/slowmode` |
  | **Permission** | `Axentra.slowchat` |
  | **Permission (bypass)** | `Axentra.slowchat.bypass` |

  **Examples:**
  /slowchat
  /slowchat 10
  /slowchat off

  > **Note:** Running `/slowchat` without arguments toggles it on/off. The default cooldown is configurable in `config.yml` with `slowchat-default-seconds`. Valid range: 1-300 seconds.

  ---

  ### /staffchat
  Staff-only chat channel. Toggle persistent staff chat mode or send a single message.

  | | |
  |---|---|
  | **Usage** | `/staffchat [message]` |
  | **Aliases** | `/sc` |
  | **Permission** | `Axentra.staffchat` |

  **Examples:**
  /staffchat
  /sc Watch this player, might be hacking

  > **Note:** Running `/staffchat` without arguments toggles staff chat mode — all your messages will go to staff chat until you toggle it off again.

  ---

  ## Messaging Commands

  ### /msg
  Sends a private message to another player.

  | | |
  |---|---|
  | **Usage** | `/msg <player> <message>` |
  | **Aliases** | `/tell`, `/whisper`, `/w`, `/message`, `/pm` |
  | **Permission** | `Axentra.msg` |
  | **Permission (bypass toggle)** | `Axentra.msg.bypass` |

  **Examples:**
  /msg OlliesWorldYT Hey, how are you?
  /w OlliesWorldYT Check this out

  > **Note:** Staff with `Axentra.socialspy` will see all private messages between players. Muted players cannot send private messages.

  ---

  ### /reply
  Replies to the last player who sent you a private message.

  | | |
  |---|---|
  | **Usage** | `/reply <message>` |
  | **Aliases** | `/r` |
  | **Permission** | `Axentra.msg` |

  **Examples:**
  /reply I'm doing great!
  /r Sure, I'll be there

  ---

  ### /msgtoggle
  Toggles whether you receive private messages from other players.

  | | |
  |---|---|
  | **Usage** | `/msgtoggle` |
  | **Permission** | `Axentra.msg` |

  > **Note:** Players with `Axentra.msg.bypass` can still message you even when your messages are toggled off.

  ---

  ## Nickname Commands

  ### /nick
  Sets your or another player's display name. Supports color codes with permission.

  | | |
  |---|---|
  | **Usage** | `/nick <nickname|off> [player]` |
  | **Aliases** | `/nickname` |
  | **Permission** | `Axentra.nick` |
  | **Permission (others)** | `Axentra.nick.others` |
  | **Permission (colors)** | `Axentra.nick.color` |

  **Examples:**
  /nick CoolName
  /nick &cRedName
  /nick off
  /nick CoolName OlliesWorldYT

  > **Note:** Nicknames must be between 2-16 characters (excluding color codes). Nicknames persist across restarts and are stored in the database. Use `/nick off` or `/nick reset` to remove.

  ---

  ### /realname
  Finds the real username of a nicknamed player.

  | | |
  |---|---|
  | **Usage** | `/realname <nickname>` |
  | **Permission** | `Axentra.realname` |

  **Examples:**
  /realname CoolName

  ---

  ### /me
  Sends an action message visible to all players.

  | | |
  |---|---|
  | **Usage** | `/me <action>` |
  | **Permission** | `Axentra.me` |

  **Examples:**
  /me is building a house

  > **Note:** Muted players cannot use this command.

  ---

  ## Social Commands

  ### /discord
  Shows the server's Discord invite link.

  | | |
  |---|---|
  | **Usage** | `/discord` |

  ---

  ### /website
  Shows the server's website URL.

  | | |
  |---|---|
  | **Usage** | `/website` |

  ---

  ### /store
  Shows the server's store link.

  | | |
  |---|---|
  | **Usage** | `/store` |

  > **Note:** All social links are configurable in `config.yml` under `social-links`.

  ---

  ### /help
  Shows all available commands in a paginated list, filtered by the player's permissions.

  | | |
  |---|---|
  | **Usage** | `/help [page]` |

  **Examples:**
  /help
  /help 2

  ---

  ## Utility Commands

  ### /anvil
  Opens an anvil without needing a physical block.

  | | |
  |---|---|
  | **Usage** | `/anvil` |
  | **Permission** | `Axentra.anvil` |

  ---

  ### /workbench
  Opens a crafting table without needing a physical block.

  | | |
  |---|---|
  | **Usage** | `/workbench` |
  | **Aliases** | `/wb`, `/craft`, `/craftingtable` |
  | **Permission** | `Axentra.workbench` |

  ---

  ### /cartography
  Opens a cartography table without needing a physical block.

  | | |
  |---|---|
  | **Usage** | `/cartography` |
  | **Aliases** | `/carto`, `/cartographytable` |
  | **Permission** | `Axentra.cartography` |

  ---

  ### /grindstone
  Opens a grindstone without needing a physical block.

  | | |
  |---|---|
  | **Usage** | `/grindstone` |
  | **Aliases** | `/grind` |
  | **Permission** | `Axentra.grindstone` |

  ---

  ### /loom
  Opens a loom without needing a physical block.

  | | |
  |---|---|
  | **Usage** | `/loom` |
  | **Permission** | `Axentra.loom` |

  ---

  ### /smithingtable
  Opens a smithing table without needing a physical block.

  | | |
  |---|---|
  | **Usage** | `/smithingtable` |
  | **Aliases** | `/smithing`, `/smith` |
  | **Permission** | `Axentra.smithingtable` |

  ---

  ### /stonecutter
  Opens a stonecutter without needing a physical block.

  | | |
  |---|---|
  | **Usage** | `/stonecutter` |
  | **Aliases** | `/stone` |
  | **Permission** | `Axentra.stonecutter` |

  ---

  ### /enderchest
  Opens your ender chest from anywhere.

  | | |
  |---|---|
  | **Usage** | `/enderchest` |
  | **Aliases** | `/ec`, `/echest` |
  | **Permission** | `Axentra.enderchest` |

  ---

  ### /clear
  Clears a player's inventory.

  | | |
  |---|---|
  | **Usage** | `/clear [player]` |
  | **Permission** | `Axentra.clear` |
  | **Permission (others)** | `Axentra.clear.others` |

  **Examples:**
  /clear
  /clear OlliesWorldYT

  ---

  ### /repair
  Repairs the durability of the item in your main hand.

  | | |
  |---|---|
  | **Usage** | `/repair` |
  | **Permission** | `Axentra.repair` |

  > **Note:** The item must be damaged and you must be holding an item.

  ---

  ### /fly
  Toggles flight mode for yourself or another player.

  | | |
  |---|---|
  | **Usage** | `/fly [player]` |
  | **Permission** | `Axentra.fly` |
  | **Permission (others)** | `Axentra.fly.others` |

  **Examples:**
  /fly
  /fly OlliesWorldYT

  ---

  ### /heal
  Fully restores a player's health.

  | | |
  |---|---|
  | **Usage** | `/heal [player]` |
  | **Permission** | `Axentra.heal` |
  | **Permission (others)** | `Axentra.heal.others` |

  **Examples:**
  /heal
  /heal OlliesWorldYT

  ---

  ### /feed
  Fully restores a player's hunger.

  | | |
  |---|---|
  | **Usage** | `/feed [player]` |
  | **Permission** | `Axentra.feed` |
  | **Permission (others)** | `Axentra.feed.others` |

  **Examples:**
  /feed
  /feed OlliesWorldYT

  ---

  ### /hat
  Places the item in your hand on your head as a helmet.

  | | |
  |---|---|
  | **Usage** | `/hat` |
  | **Permission** | `Axentra.hat` |

  > **Note:** If you are already wearing a helmet it will be swapped to your hand.

  ---

  ### /ping
  Displays your current ping or another player's ping in milliseconds.

  | | |
  |---|---|
  | **Usage** | `/ping [player]` |
  | **Permission** | `Axentra.ping` |
  | **Permission (others)** | `Axentra.ping.others` |

  **Examples:**
  /ping
  /ping OlliesWorldYT

  ---

  ### /suicide
  Instantly kills yourself.

  | | |
  |---|---|
  | **Usage** | `/suicide` |
  | **Permission** | `Axentra.suicide` |

  ---

  ### /god
  Toggles invincibility for yourself or another player.

  | | |
  |---|---|
  | **Usage** | `/god [player]` |
  | **Permission** | `Axentra.god` |
  | **Permission (others)** | `Axentra.god.others` |

  **Examples:**
  /god
  /god OlliesWorldYT

  ---

  ### /speed
  Sets the walk or fly speed for yourself or another player.

  | | |
  |---|---|
  | **Usage** | `/speed <1-10|reset> [walk\|fly] [player]` |
  | **Permission** | `Axentra.speed` |
  | **Permission (others)** | `Axentra.speed.others` |

  **Examples:**
  /speed 5
  /speed 10 fly
  /speed 3 walk OlliesWorldYT
  /speed reset
  /speed reset fly OlliesWorldYT

  > **Note:** Speed 1 is the vanilla default, 10 is the maximum.

  ---

  ### /back
  Teleports you to your previous location.

  | | |
  |---|---|
  | **Usage** | `/back` |
  | **Permission** | `Axentra.back` |

  ---

  ### /invsee
  Opens and views another player's inventory.

  | | |
  |---|---|
  | **Usage** | `/invsee <player>` |
  | **Permission** | `Axentra.invsee` |

  **Examples:**
  /invsee OlliesWorldYT

  > **Note:** Read-only mode can be configured in `config.yml` with `invsee-read-only`.

  ---

  ### /enderchestsee
  Opens and views another player's ender chest.

  | | |
  |---|---|
  | **Usage** | `/enderchestsee <player>` |
  | **Permission** | `Axentra.enderchestsee` |

  **Examples:**
  /enderchestsee OlliesWorldYT

  ---

  ## World Commands

  ### /time
  Sets or adds to the time in the world.

  | | |
  |---|---|
  | **Usage** | `/time <set\|add> <day\|noon\|night\|midnight\|ticks>` |
  | **Permission** | `Axentra.time` |

  | Shortcut | Description |
  |---|---|
  | `/day` | Sets time to day |
  | `/noon` | Sets time to noon |
  | `/night` | Sets time to night |
  | `/midnight` | Sets time to midnight |

  **Examples:**
  /time set day
  /time set 6000
  /time add 1000
  /day
  /night

  ---

  ### /weather
  Sets the weather in the world.

  | | |
  |---|---|
  | **Usage** | `/weather <clear\|rain\|storm>` |
  | **Permission** | `Axentra.weather` |

  | Shortcut | Description |
  |---|---|
  | `/sun` | Sets weather to clear |
  | `/sky` | Sets weather to clear |
  | `/rain` | Sets weather to rain |
  | `/storm` | Sets weather to thunderstorm |

  **Examples:**
  /weather clear
  /weather storm
  /sun
  /rain

  ---

  ### /spawn
  Teleports you or another player to the world spawn.

  | | |
  |---|---|
  | **Usage** | `/spawn [player]` |
  | **Permission** | `Axentra.spawn` |
  | **Permission (others)** | `Axentra.spawn.others` |
  | **Permission (bypass countdown)** | `Axentra.spawn.bypass` |

  **Examples:**
  /spawn
  /spawn OlliesWorldYT

  > **Note:** A configurable countdown applies before teleporting. Moving during the countdown cancels it. Configure with `spawn-countdown` and `spawn-countdown-seconds` in `config.yml`.

  ---

  ### /setspawn
  Sets the world spawn to your current location.

  | | |
  |---|---|
  | **Usage** | `/setspawn` |
  | **Permission** | `Axentra.setspawn` |

  ---

  ## Teleportation Commands

  ### /tpa
  Sends a teleport request to another player.

  | | |
  |---|---|
  | **Usage** | `/tpa <player>` |
  | **Permission** | `Axentra.tpa` |

  **Examples:**
  /tpa OlliesWorldYT

  > **Note:** Requests expire after 60 seconds automatically.

  ---

  ### /tpaccept
  Accepts an incoming teleport request.

  | | |
  |---|---|
  | **Usage** | `/tpaccept` |
  | **Permission** | `Axentra.tpa` |

  ---

  ### /tpdeny
  Denies an incoming teleport request.

  | | |
  |---|---|
  | **Usage** | `/tpdeny` |
  | **Permission** | `Axentra.tpa` |

  ---

  ### /tpacancel
  Cancels your outgoing teleport request.

  | | |
  |---|---|
  | **Usage** | `/tpacancel` |
  | **Permission** | `Axentra.tpa` |

  ---

  ### /tptoggle
  Toggles whether you can receive teleport requests.

  | | |
  |---|---|
  | **Usage** | `/tptoggle` |
  | **Permission** | `Axentra.tpa` |

  ---

  ## Staff Commands

  ### /vanish
  Toggles invisibility for yourself or another player.

  | | |
  |---|---|
  | **Usage** | `/vanish [player]` |
  | **Aliases** | `/v` |
  | **Permission** | `Axentra.vanish` |
  | **Permission (others)** | `Axentra.vanish.others` |
  | **Permission (see vanished)** | `Axentra.vanish.see` |

  **Examples:**
  /vanish
  /vanish OlliesWorldYT

  > **Note:** Players with `Axentra.vanish.see` will see vanished players as ghosts (spectator mode). Configure night vision, action bar, god mode, no pickup, and fake join/quit messages in `config.yml`.

  ---

  ### /warn
  Issues a warning to a player. Warnings are stored persistently in the database. Automatic punishments can be configured in `config.yml` to trigger at certain warning counts.

  | | |
  |---|---|
  | **Usage** | `/warn <player> [reason]` |
  | **Permission** | `Axentra.warn` |
  | **Permission (notifications)** | `Axentra.notify.warn` |

  **Examples:**
  /warn OlliesWorldYT
  /warn OlliesWorldYT Spamming in chat

  > **Note:** See [Warn Punishments](Installation#warn-punishments) in the config to set up automatic actions at warning thresholds.

  ---

  ### /warns
  Displays all active warnings for a player.

  | | |
  |---|---|
  | **Usage** | `/warns [player]` |
  | **Permission** | `Axentra.warns` |

  **Examples:**
  /warns
  /warns OlliesWorldYT

  ---

  ### /clearwarns
  Clears all active warnings for a player.

  | | |
  |---|---|
  | **Usage** | `/clearwarns <player>` |
  | **Permission** | `Axentra.clearwarns` |

  **Examples:**
  /clearwarns OlliesWorldYT

  ---

  ### /mute
  Prevents a player from sending chat messages permanently.

  | | |
  |---|---|
  | **Usage** | `/mute <player> [reason]` |
  | **Permission** | `Axentra.mute` |
  | **Permission (notifications)** | `Axentra.notify.mute` |

  **Examples:**
  /mute OlliesWorldYT
  /mute OlliesWorldYT Spamming

  ---

  ### /tempmute
  Temporarily mutes a player for a specified duration.

  | | |
  |---|---|
  | **Usage** | `/tempmute <player> <duration> [reason]` |
  | **Permission** | `Axentra.tempmute` |
  | **Permission (notifications)** | `Axentra.notify.mute` |

  **Duration format:** Combine any of `d` (days), `h` (hours), `m` (minutes), `s` (seconds).

  **Examples:**
  /tempmute OlliesWorldYT 30m
  /tempmute OlliesWorldYT 1h Spamming
  /tempmute OlliesWorldYT 1d12h30m Repeated violations

  > **Note:** Muted players are automatically blocked from configurable commands (msg, reply, me, etc.).

  ---

  ### /unmute
  Removes a mute from a player, allowing them to chat again.

  | | |
  |---|---|
  | **Usage** | `/unmute <player>` |
  | **Permission** | `Axentra.unmute` |

  **Examples:**
  /unmute OlliesWorldYT

  ---

  ### /kick
  Kicks a player from the server with an optional reason.

  | | |
  |---|---|
  | **Usage** | `/kick <player> [reason]` |
  | **Permission** | `Axentra.kick` |

  **Examples:**
  /kick OlliesWorldYT
  /kick OlliesWorldYT Breaking the rules

  ---

  ### /ban
  Permanently bans a player from the server.

  | | |
  |---|---|
  | **Usage** | `/ban <player> [reason]` |
  | **Permission** | `Axentra.ban` |

  **Examples:**
  /ban OlliesWorldYT
  /ban OlliesWorldYT Hacking

  > **Note:** You can ban offline players too. Banned players will see the ban reason and appeal link when they try to join.

  ---

  ### /tempban
  Temporarily bans a player for a specified duration.

  | | |
  |---|---|
  | **Usage** | `/tempban <player> <duration> [reason]` |
  | **Permission** | `Axentra.tempban` |

  **Duration format:** Combine any of `d` (days), `h` (hours), `m` (minutes), `s` (seconds).

  **Examples:**
  /tempban OlliesWorldYT 1d
  /tempban OlliesWorldYT 12h Griefing
  /tempban OlliesWorldYT 1d12h30m Ban evading

  ---

  ### /unban
  Unbans a previously banned player.

  | | |
  |---|---|
  | **Usage** | `/unban <player>` |
  | **Permission** | `Axentra.unban` |

  **Examples:**
  /unban OlliesWorldYT

  ---

  ### /banip
  Permanently bans an IP address from the server. Can target a player name or a raw IP.

  | | |
  |---|---|
  | **Usage** | `/banip <player\|ip> [reason]` |
  | **Permission** | `Axentra.banip` |

  **Examples:**
  /banip OlliesWorldYT
  /banip OlliesWorldYT Alt account
  /banip 192.168.1.1

  ---

  ### /tempbanip
  Temporarily bans an IP address for a specified duration.

  | | |
  |---|---|
  | **Usage** | `/tempbanip <player\|ip> <duration> [reason]` |
  | **Permission** | `Axentra.tempbanip` |

  **Examples:**
  /tempbanip OlliesWorldYT 7d
  /tempbanip 192.168.1.1 1d Suspicious activity

  ---

  ### /unbanip
  Unbans a previously banned IP address.

  | | |
  |---|---|
  | **Usage** | `/unbanip <ip>` |
  | **Permission** | `Axentra.unbanip` |

  **Examples:**
  /unbanip 192.168.1.1

  ---

  ## Admin Commands

  ### /gamemode
  Changes the gamemode for yourself or another player.

  | | |
  |---|---|
  | **Usage** | `/gamemode <mode> [player]` |
  | **Permission** | `Axentra.gamemode` |
  | **Permission (others)** | `Axentra.gamemode.others` |

  | Shortcut | Description |
  |---|---|
  | `/gms` | Switch to Survival |
  | `/gmc` | Switch to Creative |
  | `/gma` | Switch to Adventure |
  | `/gmsp` | Switch to Spectator |

  **Examples:**
  /gamemode survival
  /gamemode creative OlliesWorldYT
  /gmc
  /gms OlliesWorldYT

  ---

  ### /axentra
  The main Axentra administration command.

  | | |
  |---|---|
  | **Usage** | `/axentra <reload\|upgrade\|help\|information\|settings>` |
  | **Aliases** | `/ax` |
  | **Permission** | `Axentra.admin` |

  | Subcommand | Description |
  |---|---|
  | `/axentra reload` | Reloads `config.yml` and `messages.yml` without restarting |
  | `/axentra upgrade` | Checks GitHub for a newer version |
  | `/axentra help` | Shows all commands and descriptions |
  | `/axentra information` | Shows plugin information |
  | `/axentra settings` | Opens the in-game settings GUI panel |

  > **Note:** The settings GUI lets you toggle announcements (kick, ban, unban, mute, unmute, warn), gameplay settings (spawn countdown, TPA countdown, invsee read-only), vanish settings (fake join/quit, ghost effect, night vision,
god mode, no pickup), and chat controls (mute chat, slow chat, clear chat). Changes apply immediately without needing a reload.