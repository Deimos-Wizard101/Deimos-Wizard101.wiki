# Playstyles

Playstyles configure automatic combat behavior. Write rules in the text editor, one per line.

## Client Prefix

Prefix lines with `###pX` to assign rules to specific clients:

```
###p1
Tempest
Glowbug Squall

###p2
Healing Current
Pigsie
```

Lines without a prefix apply to all clients.

## Spell Casting

### By Name
```
Tempest
Scarecrow
Healing Current
```

### By Type
```
damage
heal
blade
trap
```

## Enchanting

Add an enchant in parentheses after the spell:
```
Tempest (Epic)
Scarecrow (Epic)
```

## Targeting

### Target Types
| Target | Description |
|--------|-------------|
| `self` | Cast on yourself |
| `enemy` | Cast on an enemy |
| `ally` | Cast on an ally |
| `boss` | Cast on the boss enemy |

### Syntax
```
Tempest enemy
Healing Current self
Pigsie ally
```

### Multi-Target
Use brackets for target priority:
```
Healing Current [ally, self]
```

## Priority

Spells are checked in order from top to bottom. The first castable spell is used. Use pipes `|` to separate priority groups:

```
Tempest (Epic) | Tempest | Storm Blade self
```

This tries Epic Tempest first, then regular Tempest, then Storm Blade on self.