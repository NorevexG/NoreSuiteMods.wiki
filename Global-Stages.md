# Global Stages

Global stages affect the entire server or world.

They are best used for progression that should change the shared game state for every player, including world difficulty, mob behavior, mob drops, spawn rules, raid and patrol access, dimension access, and server-wide commands.

Examples include:

- Unlocking dimension access for everyone
- Changing mob stats
- Changing boss stats
- Adding potion effects to mobs
- Changing mob drops
- Multiplying mob loot
- Enabling new mob spawns
- Changing spawn weights
- Allowing raids, patrols, or village sieges
- Running server-wide commands
- Unlocking recipes or quests for all players

## Datapack Location

Global stages are defined in a datapack under:

```text
data/<namespace>/norestages/stages/
```

The file path becomes the stage id.

Example:

```text
data/my_pack/norestages/stages/hardmode.json
```

This creates the stage id:

```text
my_pack:hardmode
```

## Basic Global Stage

```json
{
  "scope": "global",
  "display": {
    "name": "Hardmode"
  },
  "conditions": {
    "all": [
      {
        "type": "entity_killed",
        "entity": "minecraft:wither"
      }
    ]
  },
  "effects": [
    {
      "type": "server_command",
      "command": "tellraw @a {\"text\":\"Hardmode has begun.\"}"
    }
  ]
}
```

`scope` should be `global`.

`display.name` is the readable name shown in locked-content messages.

`conditions` define what unlocks the stage.

`effects` define what happens when the stage is unlocked.

## Global Stage Behavior

Global stages are stored once for the world or server.

When a global stage unlocks, it affects every player. Players who are offline when the stage unlocks will receive repeatable player effects, such as recipe unlocks and attribute modifiers, when they next log in.

Global stages are useful when one player's progress should change the world for everyone.

## Conditions

Conditions decide when a stage unlocks.

A condition is made from facts. A fact is something that has happened, such as a player killing an entity, crafting an item, entering a dimension, earning an advancement, or the server reaching a certain age.

Conditions support:

- `all`
- `any`
- `not`
- `at_least`

## All Conditions

Every condition in `all` must be true.

```json
"conditions": {
  "all": [
    {
      "type": "entity_killed",
      "entity": "minecraft:wither"
    },
    {
      "type": "dimension_entered",
      "dimension": "minecraft:the_nether"
    }
  ]
}
```

## Any Conditions

At least one condition in `any` must be true.

```json
"conditions": {
  "any": [
    {
      "type": "entity_killed",
      "entity": "minecraft:wither"
    },
    {
      "type": "entity_killed",
      "entity": "minecraft:ender_dragon"
    }
  ]
}
```

## Not Conditions

None of the conditions in `not` may be true.

```json
"conditions": {
  "all": [
    {
      "type": "server_age",
      "seconds": 1200
    }
  ],
  "not": [
    {
      "type": "stage",
      "id": "my_pack:final_age"
    }
  ]
}
```

## At Least Conditions

`at_least` requires a specific number of listed conditions to be true.

```json
"conditions": {
  "at_least": {
    "count": 2,
    "conditions": [
      {
        "type": "entity_killed",
        "entity": "minecraft:wither"
      },
      {
        "type": "entity_killed",
        "entity": "minecraft:ender_dragon"
      },
      {
        "type": "dimension_entered",
        "dimension": "minecraft:the_end"
      }
    ]
  }
}
```

This unlocks the stage when at least two of the three listed conditions are true.

## Global Triggers

The following trigger types can be used by global stages.

### Previous Stage

Requires another stage to already be unlocked.

```json
{
  "type": "stage",
  "id": "my_pack:starter"
}
```

### Advancement Completed

Unlocks when any player completes an advancement.

```json
{
  "type": "advancement",
  "advancement": "minecraft:story/mine_diamond"
}
```

### Entity Killed

Unlocks when any player kills an entity.

```json
{
  "type": "entity_killed",
  "entity": "minecraft:wither"
}
```

### Item Obtained

Unlocks when any player picks up an item.

```json
{
  "type": "item_obtained",
  "item": "minecraft:nether_star"
}
```

### Item Crafted

Unlocks when any player crafts an item.

```json
{
  "type": "item_crafted",
  "item": "minecraft:diamond_sword"
}
```

### Item Used

Unlocks when any player right-clicks with an item.

```json
{
  "type": "item_used",
  "item": "minecraft:ender_pearl"
}
```

### Block Placed

Unlocks when any player places a block.

```json
{
  "type": "block_placed",
  "block": "minecraft:beacon"
}
```

### Block Broken

Unlocks when any player breaks a block.

```json
{
  "type": "block_broken",
  "block": "minecraft:diamond_ore"
}
```

### Dimension Entered

Unlocks when any player enters a dimension.

```json
{
  "type": "dimension_entered",
  "dimension": "minecraft:the_nether"
}
```

### Player Tag

Unlocks when a player has a tag.

```json
{
  "type": "tag",
  "id": "hardmode_ready"
}
```

Minecraft player tags used through `/tag` should usually avoid colons. For example:

```mcfunction
/tag <player> add hardmode_ready
```

### Scoreboard Threshold

Unlocks when a player's score reaches a value.

```json
{
  "type": "scoreboard",
  "objective": "bosses_killed",
  "score": 3
}
```

Other accepted value keys include:

```json
"value": 3
```

```json
"min": 3
```

### Server Age

Unlocks after the server has existed for a certain amount of time.

```json
{
  "type": "server_age",
  "seconds": 600
}
```

This is especially useful for timed progression.

### FTB Quest Completed

FTB quest and chapter completions are handled through the optional `ftb` section.

```json
"ftb": {
  "triggers": [
    {
      "type": "quest",
      "id": "53AECB04E69FE831"
    }
  ]
}
```

When that FTB quest is completed, this stage is granted.

For a chapter:

```json
"ftb": {
  "triggers": [
    {
      "type": "chapter",
      "id": "16AA44942BFF7A8C"
    }
  ]
}
```

FTB integration only applies when FTB Quests is installed.

## Stage Attributes

Stage attributes are the things a global stage unlocks, grants, changes, or controls.

Global stages can use:

- Recipe and crafting restrictions
- Item use restrictions
- Block placement restrictions
- Block breaking restrictions
- Dimension entry restrictions
- Player attribute modifiers
- Player-specific commands
- Server-wide commands
- Quest unlocks
- FTB quest and chapter gates
- Entity stat rules
- Boss stat overrides
- Mob potion effects
- Mob drop changes
- Loot multipliers
- Spawn weight changes
- New mob spawns
- Raid, patrol, and village siege gates

## Recipe And Crafting Restrictions

A recipe restriction prevents players from crafting a recipe until the global stage is unlocked.

```json
"restrictions": {
  "recipes": [
    {
      "recipe": "minecraft:diamond_sword"
    }
  ]
}
```

If `showLockedRecipeTooltips` is enabled in the NoreStages config, locked recipe outputs show a tooltip.

If JEI is installed and `hideLockedJeiRecipes` is enabled, locked recipes are hidden from JEI until the stage is unlocked.

## Item Use Restrictions

An item use restriction prevents players from using an item until the global stage is unlocked.

```json
"restrictions": {
  "items": [
    {
      "item": "minecraft:ender_pearl",
      "use": true
    }
  ]
}
```

## Block Placement Restrictions

A block placement restriction prevents players from placing a block until the global stage is unlocked.

```json
"restrictions": {
  "items": [
    {
      "item": "minecraft:oak_planks",
      "place": true
    }
  ]
}
```

Block placement is handled as an item restriction because placing a block uses the block item.

## Block Breaking And Ore Mining Restrictions

A block restriction prevents players from receiving drops from a block until the global stage is unlocked.

```json
"restrictions": {
  "blocks": [
    {
      "block": "minecraft:diamond_ore"
    }
  ]
}
```

The block can still be broken, but it drops nothing until the stage is unlocked.

## Dimension Entry Restrictions

A dimension restriction prevents players from entering a dimension until the global stage is unlocked.

```json
"restrictions": {
  "dimensions": [
    {
      "dimension": "minecraft:the_end"
    }
  ]
}
```

## Player Attribute Modifiers

A global stage can grant player attributes to all players.

```json
"effects": [
  {
    "type": "attribute",
    "attribute": "minecraft:generic.max_health",
    "value": 4.0,
    "operation": "add_value"
  }
]
```

Supported operations:

```text
add_value
add_multiplied_base
add_multiplied_total
```

Aliases:

```text
multiply_base
multiply_total
multiply
```

Offline players receive repeatable global attribute effects when they next log in.

## Player Commands

A global stage can run player-specific commands for players when the effect is applied.

```json
"effects": [
  {
    "type": "player_command",
    "command": "give {player} minecraft:diamond 1"
  }
]
```

Supported placeholders:

```text
{player}
{uuid}
```

Player commands are useful for giving skill points, currency, quest points, or other progression rewards from other mods.

## Server Commands

A global stage can run a server-wide command.

```json
"effects": [
  {
    "type": "server_command",
    "command": "time set day"
  }
]
```

Server commands are best used for world-wide effects, announcements, gamerules, command-based integrations, or scripted pack events.

Example:

```json
{
  "type": "server_command",
  "command": "tellraw @a {\"text\":\"The world has entered Hardmode.\"}"
}
```

## Unlock Recipes

A global stage can award a recipe to players.

```json
"effects": [
  {
    "type": "unlock_recipe",
    "recipe": "minecraft:diamond_sword"
  }
]
```

To also prevent crafting before the stage is unlocked, add the same recipe under `restrictions.recipes`.

## Unlock Quests

A global stage can unlock a quest id inside NoreStages.

```json
"effects": [
  {
    "type": "unlock_quest",
    "quest": "my_pack:hardmode_intro"
  }
]
```

If FTB Quests and the FTB stage bridge are installed, NoreStages also attempts to grant the matching FTB stage.

## FTB Quest Gates

An FTB gate hides or locks an FTB quest or chapter until the global stage is unlocked.

```json
"ftb": {
  "gates": [
    {
      "type": "quest",
      "id": "53AECB04E69FE831",
      "scope": "global"
    }
  ]
}
```

For a chapter:

```json
"ftb": {
  "gates": [
    {
      "type": "chapter",
      "id": "16AA44942BFF7A8C",
      "scope": "global"
    }
  ]
}
```

## Entity Stat Rules

Entity stat rules change mob attributes when entities spawn.

Inside a stage file, use `entity_stats`.

```json
"entity_stats": [
  {
    "entity": "minecraft:zombie",
    "attributes": {
      "minecraft:generic.max_health": {
        "operation": "set",
        "value": 40.0
      },
      "minecraft:generic.attack_damage": {
        "operation": "add",
        "value": 2.0
      }
    }
  }
]
```

Supported operations:

```text
set
add
multiply
mul
```

Examples:

```json
{
  "entity": "minecraft:wither_skeleton",
  "attributes": {
    "minecraft:generic.max_health": {
      "operation": "set",
      "value": 50.0
    }
  }
}
```

```json
{
  "entity": "minecraft:wither",
  "attributes": {
    "minecraft:generic.max_health": {
      "operation": "multiply",
      "value": 2.0
    }
  }
}
```

```json
{
  "entity": "minecraft:blaze",
  "attributes": {
    "minecraft:generic.max_health": {
      "operation": "add",
      "value": 35.0
    }
  }
}
```

Unknown or unsupported attributes are skipped and logged.

## Boss Stat Overrides

Boss stat overrides use the same `entity_stats` system.

Example:

```json
"entity_stats": [
  {
    "entity": "minecraft:ravager",
    "attributes": {
      "minecraft:generic.max_health": {
        "operation": "set",
        "value": 150.0
      },
      "minecraft:generic.attack_damage": {
        "operation": "set",
        "value": 18.0
      },
      "minecraft:generic.armor": {
        "operation": "set",
        "value": 10.0
      },
      "minecraft:generic.movement_speed": {
        "operation": "set",
        "value": 0.36
      }
    }
  }
]
```

This is useful for boss balancing because the rule applies whenever that entity spawns.

## Persistent Entity Stats

By default, entity stat rules are applied when the entity joins the world.

If `persistent` is true, NoreStages reapplies the attribute rule while the entity is alive.

```json
"entity_stats": [
  {
    "entity": "minecraft:zombie",
    "persistent": true,
    "attributes": {
      "minecraft:generic.max_health": {
        "operation": "set",
        "value": 40.0
      }
    }
  }
]
```

Use persistent rules carefully. They are useful when other mods might try to change the same mob's attributes after spawn.

## Mob Potion Effects

Entity stat rules can also give potion effects to mobs.

```json
"entity_stats": [
  {
    "entity": "minecraft:zombie",
    "effects": [
      {
        "effect": "minecraft:glowing",
        "duration": -1,
        "amplifier": 0,
        "chance": 1.0
      }
    ]
  }
]
```

Effect fields:

```text
effect
duration
amplifier
ambient
visible
show_icon
chance
```

`chance` is from `0.0` to `1.0`.

`1.0` means 100 percent chance.

`0.5` means 50 percent chance.

## Random Mob Effects

A random effect group chooses one effect from a list.

```json
"entity_stats": [
  {
    "entity": "minecraft:zombie",
    "random_effects": [
      {
        "chance": 1.0,
        "effects": [
          {
            "effect": "minecraft:speed",
            "duration": -1,
            "amplifier": 0
          },
          {
            "effect": "minecraft:strength",
            "duration": -1,
            "amplifier": 0
          },
          {
            "effect": "minecraft:glowing",
            "duration": -1,
            "amplifier": 0
          }
        ]
      }
    ]
  }
]
```

## Mob Drop Changes

Mob drops are changed with `loot_rules`.

```json
"loot_rules": [
  {
    "entity": "minecraft:zombie",
    "drops": [
      {
        "item": "minecraft:diamond",
        "count": 1,
        "chance": 1.0
      }
    ]
  }
]
```

`chance` is from `0.0` to `1.0`.

## Loot Multipliers

A loot multiplier copies existing drops.

```json
"loot_rules": [
  {
    "entity": "minecraft:zombie",
    "multiplier": 2.0
  }
]
```

A multiplier of `2.0` doubles existing drops.

A multiplier of `1.5` gives one extra guaranteed copy for every two drops on average, using the fractional chance.

You can combine a multiplier with bonus drops.

```json
"loot_rules": [
  {
    "entity": "minecraft:zombie",
    "multiplier": 2.0,
    "drops": [
      {
        "item": "minecraft:diamond",
        "count": 1,
        "chance": 1.0
      }
    ]
  }
]
```

## Spawn Rules

Spawn rules are changed with `spawn_rules`.

Spawn rules can:

- Add an entity to a spawn list
- Remove an entity from a spawn list
- Set an entity's spawn weight
- Multiply an entity's spawn weight
- Limit the rule to dimensions
- Limit the rule to biomes

## Add New Mob Spawns

```json
"spawn_rules": [
  {
    "entity": "minecraft:piglin",
    "action": "add",
    "category": "monster",
    "weight": 100,
    "min_count": 1,
    "max_count": 3,
    "dimensions": [
      "minecraft:overworld"
    ]
  }
]
```

When adding a mob to a dimension or biome where it does not normally spawn, NoreStages also helps the mob pass natural spawn placement checks.

## Spawn In Specific Biomes

```json
"spawn_rules": [
  {
    "entity": "minecraft:witch",
    "action": "add",
    "category": "monster",
    "weight": 200,
    "min_count": 1,
    "max_count": 1,
    "biomes": [
      "minecraft:plains"
    ]
  }
]
```

Biome-specific rules take priority over broader dimension rules for the same entity.

## Change Spawn Weight

Set a mob's spawn weight:

```json
"spawn_rules": [
  {
    "entity": "minecraft:witch",
    "action": "set_weight",
    "weight": 500,
    "biomes": [
      "minecraft:plains"
    ]
  }
]
```

Multiply a mob's existing spawn weight:

```json
"spawn_rules": [
  {
    "entity": "minecraft:zombie",
    "action": "multiply_weight",
    "multiplier": 2.0,
    "dimensions": [
      "minecraft:overworld"
    ]
  }
]
```

Remove a mob from a spawn list:

```json
"spawn_rules": [
  {
    "entity": "minecraft:creeper",
    "action": "remove",
    "dimensions": [
      "minecraft:overworld"
    ]
  }
]
```

Supported spawn actions:

```text
add
set_weight
set
multiply_weight
multiply
mul
remove
disable
```

## World Event Gates

World event gates control vanilla raid-like events.

NoreStages currently supports:

```text
minecraft:raid
minecraft:patrol
minecraft:village_siege
```

If no gate exists for an event, that event is allowed normally.

If a gate exists for an event, that event is blocked until at least one active gate allows it.

## Allow Raids After A Stage

```json
"world_events": [
  {
    "event": "minecraft:raid"
  }
]
```

Because this rule is inside a global stage, raids are blocked until this stage is unlocked. After the stage is unlocked, raids are allowed.

## Allow Patrols After A Stage

```json
"world_events": [
  {
    "event": "minecraft:patrol"
  }
]
```

## Allow Village Sieges After A Stage

```json
"world_events": [
  {
    "event": "minecraft:village_siege"
  }
]
```

## Disable A World Event

A world event can be explicitly blocked with `allow: false`.

```json
"world_events": [
  {
    "event": "minecraft:raid",
    "allow": false
  }
]
```

Accepted gate fields:

```text
allow
enabled
multiplier
frequency
```

For raid, patrol, and village siege gates, values above `0` mean allowed when active. Values of `0` mean blocked.

## Full Global Stage Example

```json
{
  "scope": "global",
  "display": {
    "name": "Hardmode"
  },
  "conditions": {
    "all": [
      {
        "type": "entity_killed",
        "entity": "minecraft:wither"
      }
    ]
  },
  "effects": [
    {
      "type": "server_command",
      "command": "tellraw @a {\"text\":\"Hardmode has begun.\"}"
    },
    {
      "type": "unlock_recipe",
      "recipe": "minecraft:diamond_sword"
    }
  ],
  "restrictions": {
    "recipes": [
      {
        "recipe": "minecraft:diamond_sword"
      }
    ],
    "blocks": [
      {
        "block": "minecraft:diamond_ore"
      }
    ],
    "dimensions": [
      {
        "dimension": "minecraft:the_end"
      }
    ]
  },
  "entity_stats": [
    {
      "entity": "minecraft:zombie",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "set",
          "value": 40.0
        },
        "minecraft:generic.attack_damage": {
          "operation": "add",
          "value": 2.0
        }
      },
      "effects": [
        {
          "effect": "minecraft:glowing",
          "duration": -1,
          "amplifier": 0,
          "chance": 1.0
        }
      ]
    }
  ],
  "loot_rules": [
    {
      "entity": "minecraft:zombie",
      "multiplier": 2.0,
      "drops": [
        {
          "item": "minecraft:diamond",
          "count": 1,
          "chance": 1.0
        }
      ]
    }
  ],
  "spawn_rules": [
    {
      "entity": "minecraft:piglin",
      "action": "add",
      "category": "monster",
      "weight": 100,
      "min_count": 1,
      "max_count": 3,
      "dimensions": [
        "minecraft:overworld"
      ]
    },
    {
      "entity": "minecraft:witch",
      "action": "multiply_weight",
      "multiplier": 3.0,
      "biomes": [
        "minecraft:plains"
      ]
    }
  ],
  "world_events": [
    {
      "event": "minecraft:raid"
    },
    {
      "event": "minecraft:patrol"
    },
    {
      "event": "minecraft:village_siege"
    }
  ],
  "ftb": {
    "gates": [
      {
        "type": "quest",
        "id": "53AECB04E69FE831",
        "scope": "global"
      }
    ]
  }
}
```

## Admin Commands

Grant a global stage:

```mcfunction
/norestages grant global <stage>
```

List global stages:

```mcfunction
/norestages list global
```

Revoke a global stage:

```mcfunction
/norestages revoke global <stage>
```

Reset global NoreStages progress:

```mcfunction
/norestages reset global
```

Reload datapack data:

```mcfunction
/reload
/norestages reload
```

## Debug Commands

Debug commands are controlled by the NoreStages config option:

```text
enableDebugCommands
```

When enabled, useful global debugging commands include:

```mcfunction
/norestages debug global
```

```mcfunction
/norestages debug spawns
```

```mcfunction
/norestages debug spawns here
```

```mcfunction
/norestages debug spawns stats
```

```mcfunction
/norestages debug loot
```

```mcfunction
/norestages debug events
```

## Global Only Summary

Use global stages for shared world progression.

Good global stage attributes:

- Server-wide commands
- Recipe unlocks
- Recipe crafting gates
- Item use gates
- Block placement gates
- Block breaking or mining gates
- Dimension entry gates
- Player attributes for all players
- Player-specific commands for all players
- Quest unlocks
- FTB quest or chapter gates
- Mob stat changes
- Boss stat overrides
- Mob potion effects
- Mob drop changes
- Loot multipliers
- Spawn weight changes
- New mob spawns
- Raid gates
- Patrol gates
- Village siege gates

Use local stages instead for progression that should belong to a specific player or team.