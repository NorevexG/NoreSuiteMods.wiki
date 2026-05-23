# Local Stages

Local stages affect a specific player. If NoreTeams is installed, local stage unlocks can also be shared to that player's teammates.

Local stages are best used for progression that should follow a player or team instead of changing the entire server.

Examples include:

- Unlocking recipes for a player or team
- Allowing item use
- Allowing block placement
- Allowing block breaking or ore mining
- Allowing dimension entry
- Granting player attributes
- Running player-specific commands
- Unlocking quests
- Hiding or revealing FTB Quests content

## Datapack Location

Local stages are defined in a datapack under:

```text
data/<namespace>/norestages/stages/
```

The file path becomes the stage id.

Example:

```text
data/my_pack/norestages/stages/early_mining.json
```

This creates the stage id:

```text
my_pack:early_mining
```

## Basic Local Stage

```json
{
  "scope": "local",
  "display": {
    "name": "Early Mining"
  },
  "conditions": {
    "all": [
      {
        "type": "block_broken",
        "block": "minecraft:stone"
      }
    ]
  },
  "effects": [
    {
      "type": "player_command",
      "command": "tellraw {player} {\"text\":\"Early Mining unlocked.\"}"
    }
  ]
}
```

`scope` should be `local`.

`display.name` is the readable name shown in locked-content messages.

`conditions` define what unlocks the stage.

`effects` define what happens when the stage is unlocked.

## Local Stage Behavior

Without NoreTeams installed, local stages apply only to the player who unlocks them.

With NoreTeams installed, local stages can be shared to teammates when a player unlocks them. The shared stage is applied to teammates as their own local stage.

A teammate will only receive a shared local stage if they satisfy that stage's required previous-stage conditions. This prevents a player from being pulled past missing prerequisite stages.

## Conditions

Conditions decide when a stage unlocks.

A condition is made from facts. A fact is something the player has done, such as killing an entity, crafting an item, entering a dimension, or earning an advancement.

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
      "type": "item_obtained",
      "item": "minecraft:diamond"
    },
    {
      "type": "entity_killed",
      "entity": "minecraft:zombie"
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
      "type": "item_obtained",
      "item": "minecraft:diamond"
    },
    {
      "type": "item_obtained",
      "item": "minecraft:emerald"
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
      "type": "block_broken",
      "block": "minecraft:stone"
    }
  ],
  "not": [
    {
      "type": "stage",
      "id": "my_pack:late_game"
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
        "entity": "minecraft:zombie"
      },
      {
        "type": "entity_killed",
        "entity": "minecraft:skeleton"
      },
      {
        "type": "entity_killed",
        "entity": "minecraft:spider"
      }
    ]
  }
}
```

This unlocks the stage when the player has killed at least two of the three listed mobs.

## Local Triggers

The following trigger types can be used by local stages.

### Previous Stage

Requires another stage to already be unlocked.

```json
{
  "type": "stage",
  "id": "my_pack:starter"
}
```

### Advancement Completed

Unlocks from a Minecraft advancement.

```json
{
  "type": "advancement",
  "advancement": "minecraft:story/mine_stone"
}
```

### Entity Killed

Unlocks when the player kills an entity.

```json
{
  "type": "entity_killed",
  "entity": "minecraft:zombie"
}
```

### Item Obtained

Unlocks when the player picks up an item.

```json
{
  "type": "item_obtained",
  "item": "minecraft:diamond"
}
```

### Item Crafted

Unlocks when the player crafts an item.

```json
{
  "type": "item_crafted",
  "item": "minecraft:diamond_sword"
}
```

### Item Used

Unlocks when the player right-clicks with an item.

```json
{
  "type": "item_used",
  "item": "minecraft:ender_pearl"
}
```

### Block Placed

Unlocks when the player places a block.

```json
{
  "type": "block_placed",
  "block": "minecraft:crafting_table"
}
```

### Block Broken

Unlocks when the player breaks a block.

```json
{
  "type": "block_broken",
  "block": "minecraft:dirt"
}
```

### Dimension Entered

Unlocks when the player enters a dimension.

```json
{
  "type": "dimension_entered",
  "dimension": "minecraft:the_nether"
}
```

### Player Tag

Unlocks when the player has a tag.

```json
{
  "type": "tag",
  "id": "my_tag"
}
```

Minecraft player tags used through `/tag` should usually avoid colons. For example:

```mcfunction
/tag <player> add my_tag
```

The datapack condition may use either `my_tag` or `minecraft:my_tag`.

### Scoreboard Threshold

Unlocks when the player's score reaches a value.

```json
{
  "type": "scoreboard",
  "objective": "zombies_killed",
  "score": 5
}
```

Other accepted value keys include:

```json
"value": 5
```

```json
"min": 5
```

### Server Age

Unlocks after the server has existed for a certain amount of time.

```json
{
  "type": "server_age",
  "seconds": 120
}
```

Server age can be used on local stages, but it is usually more useful for global stages.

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

Stage attributes are the things a local stage unlocks, grants, or controls.

Local stages can use:

- Recipe and crafting restrictions
- Item use restrictions
- Block placement restrictions
- Block breaking restrictions
- Dimension entry restrictions
- Player attribute modifiers
- Player-specific commands
- Quest unlocks
- FTB quest and chapter gates

Local stages should not be used for global world difficulty changes such as mob stat changes, mob drops, spawn rules, or raid gates. Those belong on global stages.

## Recipe And Crafting Restrictions

A recipe restriction prevents the player from crafting a recipe until they have the stage.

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

If JEI is installed and `hideLockedJeiRecipes` is enabled, locked recipes are hidden from JEI until the player has the required stage.

## Item Use Restrictions

An item use restriction prevents the player from using an item until they have the stage.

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

A block placement restriction prevents the player from placing a block until they have the stage.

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

A block restriction prevents the player from receiving drops from a block until they have the stage.

```json
"restrictions": {
  "blocks": [
    {
      "block": "minecraft:coal_ore"
    }
  ]
}
```

The block can still be broken, but it drops nothing until the stage is unlocked. This mimics vanilla behavior such as mining diamond ore with the wrong tool.

## Dimension Entry Restrictions

A dimension restriction prevents the player from entering a dimension until they have the stage.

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

A local stage can grant player attributes.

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

Examples:

```json
{
  "type": "attribute",
  "attribute": "minecraft:generic.attack_damage",
  "value": 2.0,
  "operation": "add_value"
}
```

```json
{
  "type": "attribute",
  "attribute": "minecraft:generic.movement_speed",
  "value": 0.1,
  "operation": "add_multiplied_total"
}
```

Unknown or unsupported attributes are skipped and logged.

## Player Commands

A local stage can run a command for the player.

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

Example:

```json
{
  "type": "player_command",
  "command": "tellraw {player} {\"text\":\"You unlocked the mining stage.\"}"
}
```

Player commands are useful for giving skill points, currency, quest points, or other progression rewards from other mods.

## Unlock Recipes

A local stage can award a recipe to the player.

```json
"effects": [
  {
    "type": "unlock_recipe",
    "recipe": "minecraft:diamond_sword"
  }
]
```

This gives the player the recipe book unlock.

To also prevent crafting before the stage is unlocked, add the same recipe under `restrictions.recipes`.

## Unlock Quests

A local stage can unlock a quest id inside NoreStages.

```json
"effects": [
  {
    "type": "unlock_quest",
    "quest": "my_pack:first_boss"
  }
]
```

If FTB Quests and the FTB stage bridge are installed, NoreStages also attempts to grant the matching FTB stage.

## FTB Quest Gates

An FTB gate hides or locks an FTB quest or chapter until the stage is unlocked.

```json
"ftb": {
  "gates": [
    {
      "type": "quest",
      "id": "53AECB04E69FE831",
      "scope": "local"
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
      "scope": "local"
    }
  ]
}
```

When NoreQuest is installed, local quest sharing respects NoreQuest completion mode. Solo quests stay solo, while team or allied quests can be shared to teammates.

## Full Local Stage Example

```json
{
  "scope": "local",
  "display": {
    "name": "Local Mining Stage"
  },
  "conditions": {
    "all": [
      {
        "type": "stage",
        "id": "my_pack:starter"
      },
      {
        "type": "block_broken",
        "block": "minecraft:stone"
      }
    ],
    "any": [
      {
        "type": "item_obtained",
        "item": "minecraft:iron_ingot"
      },
      {
        "type": "item_obtained",
        "item": "minecraft:copper_ingot"
      }
    ]
  },
  "effects": [
    {
      "type": "unlock_recipe",
      "recipe": "minecraft:iron_pickaxe"
    },
    {
      "type": "attribute",
      "attribute": "minecraft:generic.max_health",
      "value": 2.0,
      "operation": "add_value"
    },
    {
      "type": "player_command",
      "command": "tellraw {player} {\"text\":\"Local Mining Stage unlocked.\"}"
    }
  ],
  "restrictions": {
    "blocks": [
      {
        "block": "minecraft:coal_ore"
      },
      {
        "block": "minecraft:iron_ore"
      }
    ],
    "items": [
      {
        "item": "minecraft:ender_pearl",
        "use": true
      },
      {
        "item": "minecraft:oak_planks",
        "place": true
      }
    ],
    "recipes": [
      {
        "recipe": "minecraft:iron_pickaxe"
      }
    ],
    "dimensions": [
      {
        "dimension": "minecraft:the_nether"
      }
    ]
  },
  "ftb": {
    "gates": [
      {
        "type": "quest",
        "id": "53AECB04E69FE831",
        "scope": "local"
      }
    ]
  }
}
```

## Admin Commands

Grant a local stage:

```mcfunction
/norestages grant local <player> <stage>
```

List a player's local stages:

```mcfunction
/norestages list local <player>
```

Revoke a local stage:

```mcfunction
/norestages revoke local <player> <stage>
```

Reset a player's local NoreStages progress:

```mcfunction
/norestages reset local <player>
```

Reload datapack data:

```mcfunction
/reload
/norestages reload
```

## Local Only Summary

Use local stages for player or team progression.

Good local stage attributes:

- Recipe unlocks
- Recipe crafting gates
- Item use gates
- Block placement gates
- Block breaking or mining gates
- Dimension entry gates
- Player attributes
- Player-specific commands
- Quest unlocks
- FTB quest or chapter gates

Use global stages instead for:

- Mob stat changes
- Boss stat overrides
- Mob drop changes
- Loot multipliers
- Spawn weight changes
- New mob spawns
- Mob potion effects
- Raid, patrol, or village siege gates
- Server-wide commands