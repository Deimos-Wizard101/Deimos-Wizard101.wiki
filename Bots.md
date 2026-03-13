# Bots

Bots execute a sequence of commands line by line. Write commands in the text editor, one per line.

## Client Selector

Prefix any command with a client selector to target specific clients:

```
p1 teleport quest
p2 sendkey A
p1:p3 sleep 2
```

- `p1`, `p2`, etc. — Target a specific client by number
- `p1:p3` — Target a range of clients

## Movement Commands

| Command | Description |
|---------|-------------|
| `teleport quest` | Teleport to the quest objective |
| `teleport mob` | Teleport to the nearest mob |
| `teleport <x> <y> <z>` | Teleport to coordinates |
| `teleport +<x> +<y> +<z>` | Teleport relative to current position (offset) |
| `teleport -<x> -<y> -<z>` | Teleport relative (negative offset) |
| `teleport navmap <x> <y> <z>` | Teleport to nearest point on navmap to coordinates |
| `teleport p2` | Teleport to another client's position |
| `walkto <x> <y> <z>` / `goto` | Walk to coordinates |
| `entitytp <name>` | Teleport to an entity by name (vague match) |
| `friendtp <name>` | Teleport via the friend list by character name |
| `tozone <zone>` | Navigate to a zone by name |

## Wait Commands

| Command | Description |
|---------|-------------|
| `waitfordialog` | Waits for a dialogue window to appear |
| `waitforbattle` | Waits for combat to start |
| `waitforzonechange` | Waits for a zone transition |
| `waitforfree` | Waits until the client is in a free state |
| `waitforwindow <path>` | Waits for a specific UI window to become visible |

Add `completion` after any wait command to wait for the condition to end instead:
```
waitforbattle completion
```

## Input Commands

| Command | Description |
|---------|-------------|
| `sendkey <key>` | Sends a keyboard key press |
| `click <x> <y>` | Clicks at screen coordinates |
| `clickwindow <path>` | Clicks a UI window element by path |

## Item Commands

| Command | Description |
|---------|-------------|
| `usepotion [health\|mana] [threshold]` | Uses a potion, optionally with a health/mana threshold |
| `buypotions [ifneeded]` | Refills potions. `ifneeded` only buys if not full |

## Account Commands

| Command | Description |
|---------|-------------|
| `relog` / `logoutandin` | Logs out and back in |

## Utility Commands

| Command | Description |
|---------|-------------|
| `sleep <seconds>` / `wait` / `delay` | Pauses execution |
| `log <message>` / `debug` / `print` | Logs a message to console |
| `kill` / `stop` / `end` | Stops the bot |

## Web Source Commands

Load bot commands from a URL:

```
webpage <url>
pull <url>
embed <url>
```

## Import / Export

- **Import** — Load a bot script from a `.txt` file
- **Export** — Save the current bot script to a `.txt` file