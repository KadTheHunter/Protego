<p align="center">
  <img src="src/main/resources/logo.png" alt="Protego Logo" width="100" height="100">
</p>

<div align="center">

# Protego

</div>

<div align="center">

**A simple, zero-dependency entity protection and sanitization plugin for Minecraft servers.**

*Name inspired by the Shield Charm from Harry Potter.*

[![Discord](https://img.shields.io/badge/Discord-Flagship-000000?style=for-the-badge&logo=discord&logoColor=39FF14)](https://discord.gg/gvY4rYTgMa)

</div>

## Features

### Entity Protection
- **Hanging Entity Shield**: Prevents projectiles and explosions from destroying Item Frames, Paintings, and other hanging entities

### Entity Spawn Control
- **Beehive Sanitization**: Automatically clears bees from hives/nests with more than 3 bees (prevents NBT stuffed-beehive lag exploits)
- **Block Entity Types**: Completely prevent specific entity types from spawning (e.g., Wither, Ender Dragon, Primed TNT)
- **Strip Functionality**: Allow entities to spawn but neuter dangerous functionality (command block minecarts execute nothing, spawner minecarts never spawn)
- **Global Chunk Limits**: Set a maximum number of entities per chunk to prevent lag (with configurable exclusions e.g., Display entities)
- **Passenger Control**: Blacklist or whitelist specific passenger entity types, and recursively sanitize nested passengers
- **Exploit Prevention**: Completely prevents Decimator and Selector Overload attacks from occurring

### Cleanup Commands
- **`/evanesco`**: Removes entities in a radius of chunks around you. Run it with no flags for a broad sweep, or pass targeting flags to clean up specific types.
*Name inspired by the Vanishing Spell from Harry Potter.*

Player-only, and requires `protego.evanesco`. The radius is in **chunks**, defaults to your configured maximum, and is clamped between 1 and that maximum. Only loaded chunks are touched, and players are never removed.

**WARNING:** With no flags, `/evanesco` removes *everything* in range except players and anything on your keep-list. That is a broad cleanup, not just the undead armor stands it used to target. The keep-list is your only safety net!

#### Targeting Flags
Flags are single letters, combinable in one token (`-pd`) or separate (`-p -d`). A bare number sets the chunk radius.

| Flag | Removes |
|------|---------|
| `-a` | All Armor Stands |
| `-u` | "Undead" Armor Stands (Health <= 0) |
| `-m` | All Minecarts |
| `-p` | All Projectiles (arrows, fireballs, tridents, ender pearls, potions, snowballs, eggs, fireworks, etc.) |
| `-i` | All Dropped Items |
| `-d` | All Display Entities (Text, Block, Item, Marker, Interaction) |

With flags, only the selected groups are removed; the keep-list ONLY applies to the untargeted sweep.

*Combining `-u` with `-a` still only removes the undead ones. `-u` takes precedence for armor stands.*

#### Examples

```
/evanesco          # broad sweep, default radius, keep-list honored
/evanesco 5        # broad sweep, 5-chunk radius
/evanesco -u       # just the undead armor stands
/evanesco -pd 3    # projectiles + displays, 3-chunk radius
/evanesco -i 10    # dropped items, 10-chunk radius
```

Flags can be seen in-game with `/protego evanesco`.

## Installation
1. Download the latest release
2. Place `Protego.jar` in your server's `plugins` folder
3. Restart the server
4. Edit `plugins/Protego/config.yml` as needed
5. Reload with `/protego reload` or restart again

## Configuration
The configuration file is automatically generated on first run. The default configuration is shown below:

```yaml
# Entity types that are completely blocked from spawning
# Use Bukkit EntityType names (uppercase)
blocked-entity-types:
  - "ENDER_DRAGON"
  - "WITHER"
  - "FALLING_BLOCK"
  - "TNT"

# Entity types that can be spawned but will be stripped specially
# Use Bukkit EntityType names (uppercase)
# ENTITIES OTHER THAN THOSE LISTED ARE NOT CURRENTLY SUPPORTED!
strip-functionality-types:
  - "MINECART_COMMAND"
  - "MINECART_MOB_SPAWNER"

# Passenger Type blacklist - these Passengers will be stripped from ALL spawned entities
# If this list is not empty, it takes priority over the whitelist
passenger-blacklist: []

# Passenger Type whitelist - ONLY these Passengers will be kept (all others stripped)
# Only used if passenger-blacklist is empty
passenger-whitelist:
  - "TEXT_DISPLAY"
  - "BLOCK_DISPLAY"
  - "ITEM_DISPLAY"
  - "MARKER"
  - "INTERACTION"
  - "ARMOR_STAND"

# Global maximum number of entities allowed per chunk (-1 for unlimited)
global-entity-per-chunk-limit: 100

# Entity types that don't count toward the per-chunk limit
# Use Bukkit EntityType names (uppercase)
chunk-limit-exclusions:
  - "TEXT_DISPLAY"
  - "BLOCK_DISPLAY"
  - "ITEM_DISPLAY"
  - "MARKER"
  - "INTERACTION"
  - "ITEM_FRAME"
  - "GLOW_ITEM_FRAME"
  - "PAINTING"
  - "LEASH_KNOT"

# Entities that are NEVER removed by /evanesco (unless forcefully targeted by a flag)
# Use Bukkit EntityType names (uppercase)
evanesco-keep-list:
  - "TEXT_DISPLAY"
  - "BLOCK_DISPLAY"
  - "ITEM_DISPLAY"
  - "MARKER"
  - "INTERACTION"
  - "ITEM_FRAME"
  - "GLOW_ITEM_FRAME"
  - "PAINTING"
  - "LEASH_KNOT"

# Maximum chunk radius /evanesco can search to prevent lag spikes
# 1 = 3x3 chunks, 5 = 11x11 chunks. Do NOT set this above 10.
evanesco-max-radius: 5

# Decimator / Selector Overload mitigation limits for items
#####################################################################
#   DO NOT CHANGE THESE VALUES UNLESS YOU KNOW WHAT YOU ARE DOING!  #
# CHANGING THESE VALUES CAN OPEN ATTACK VECTORS FOR MALICIOUS DATA! #
#####################################################################
# Maximum allowed serialized NBT string length for entity/block data
item-max-characters: 65536
# Maximum allowed recursive depth for NBT tags
item-max-depth: 12
# Maximum allowed total NBT nodes
item-max-nodes: 10000
```

## Commands
| Command | Description | Permission |
|---------|-------------|------------|
| `/evanesco` | Removes entities in a chunk-based radius, with optional targeting flags | `protego.evanesco` |
| `/protego` | Reloads the configuration, or shows Evanesco help (`/protego evanesco`) | `protego.reload` |

## Permissions
| Permission         | Description                                                                                  | Default |
|--------------------|----------------------------------------------------------------------------------------------|---------|
| `protego.evanesco` | Allows use of the `/evanesco` command                                                        | OP      |
| `protego.notify`   | Receive notifications when Protego sanitizes a beehive or `/evanesco` cleans up armor stands | OP      |
| `protego.reload`   | Reloads the plugin configuration                                                             | OP      |

## Technical Details
- **Single Plugin**: No additional plugins or external libraries required
- **Performance**: Uses efficient chunk-based entity scanning and event-driven sanitization
- **Compatibility**: Works with Paper, Purpur, and other Bukkit-compatible server software
- **API Version**: 1.21+

## Why Protego?
Most entity protection plugins are bloated, poorly maintained, or require complex configurations. Protego is designed to be:

- **Simple**: One config file, clear options, no bloat
- **Fast**: Minimal overhead, event-driven design
- **Secure**: Prevents common NBT exploits and lag machines
- **Flexible**: Granular control over what entities can exist and how they behave

## Community
Questions, chat and informal help: [Join the Discord](https://discord.gg/gvY4rYTgMa).

Bugs and feature requests: [GitHub Issues](https://github.com/KadTheHunter/Protego/issues).

## License
This plugin is provided under the [MIT License](LICENSE).

## Credits
- **Kaddicus** - Original author and maintainer
- **[noramibu](https://github.com/noramibu)** - Designer of the protections against Decimator and Selector Overload attacks
- **Harry Potter** - For the inspiration (Protego = Shield Charm, Evanesco = Vanishing Spell)
