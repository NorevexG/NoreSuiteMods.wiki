# Enemy Ranks

Enemy ranks let datapacks mark certain mobs as being above the player's current progression level.

This is not a level system. It does not change mob stats by itself. Instead, it gives players a visual warning when an entity is ranked higher than they are.

Enemy ranks are useful for:

- Showing that a boss is too difficult right now
- Warning players about mobs from later progression stages
- Marking enemies that were strengthened by global stages
- Giving progression-heavy packs clearer combat readability

## How It Works

A datapack defines an ordered list of ranks.

The first rank is the weakest rank. Later ranks are stronger.

Example:

```json
{
  "default": "my_pack:rank_0",
  "warning_difference": 1,
  "deadly_difference": 2,
  "ranks": [
    "my_pack:rank_0",
    "my_pack:rank_1",
    "my_pack:rank_2",
    "my_pack:rank_3"
  ]
}
```

If a player is `my_pack:rank_0` and a zombie is `my_pack:rank_1`, the zombie is one rank above the player.

If a player is `my_pack:rank_0` and a skeleton is `my_pack:rank_2`, the skeleton is two ranks above the player.

NoreStages uses that difference to decide which icon to show.

## Rank Indicators

NoreStages has two built-in enemy rank indicators:

- Warning icon
- Deadly icon

The icon shown depends on the difference between the entity rank and the player's effective rank.

Using this config:

```json
{
  "warning_difference": 1,
  "deadly_difference": 2
}
```

The behavior is:

- Entity rank is equal to or below player rank: no icon
- Entity rank is 1 rank above player rank: warning icon
- Entity rank is 2 or more ranks above player rank: deadly icon

## Datapack Structure

Enemy rank files go in:

```text
data/<namespace>/norestages/ranks/
```

Example:

```text
my_datapack/
  pack.mcmeta
  data/
    my_pack/
      norestages/
        ranks/
          ranks.json
```

## Defining Ranks

A basic rank definition:

```json
{
  "default": "my_pack:rank_0",
  "warning_difference": 1,
  "deadly_difference": 2,
  "ranks": [
    "my_pack:rank_0",
    "my_pack:rank_1",
    "my_pack:rank_2"
  ]
}
```

The `ranks` list must be ordered from weakest to strongest.

The `default` rank is used when a player does not have any rank yet.

## Alternate Indicator Format

The warning and deadly thresholds can also be placed inside an `indicators` object:

```json
{
  "default": "my_pack:rank_0",
  "ranks": [
    "my_pack:rank_0",
    "my_pack:rank_1",
    "my_pack:rank_2"
  ],
  "indicators": {
    "warning_difference": 1,
    "deadly_difference": 2
  }
}
```

Both formats are valid.

## Giving Players Ranks

Stages can set a player's rank with the `set_rank` stage attribute.

Example local stage:

```json
{
  "scope": "local",
  "triggers": [
    {
      "type": "tag",
      "tag": "my_pack:rank_1"
    }
  ],
  "effects": [
    {
      "type": "set_rank",
      "rank": "my_pack:rank_1"
    }
  ]
}
```

When the player receives the stage, their local rank becomes `my_pack:rank_1`.

## Global Ranks

Global stages can also set ranks.

Example:

```json
{
  "scope": "global",
  "triggers": [
    {
      "type": "command",
      "id": "my_pack:hardmode"
    }
  ],
  "effects": [
    {
      "type": "set_rank",
      "rank": "my_pack:rank_2"
    }
  ]
}
```

A global rank affects the whole server.

## Effective Player Rank

A player's effective rank is the strongest rank from:

- The default rank
- The current global rank
- The player's current local rank

If NoreTeams is installed, local stage progress may be shared with the player's team, depending on how the local stage is unlocked.

Ranks are progression-style. They promote upward. They are not meant to downgrade automatically.

Resetting local or global progress can clear stored rank progress.

## Assigning Ranks To Entities

Entity ranks are assigned through entity stat rules.

Rank-only rules are valid. You do not need to change health, damage, armor, or any other attribute.

Example:

```json
{
  "rules": [
    {
      "entity": "minecraft:zombie",
      "rank": "my_pack:rank_1"
    },
    {
      "entity": "minecraft:skeleton",
      "rank": "my_pack:rank_2"
    }
  ]
}
```

This file goes in:

```text
data/<namespace>/norestages/entity_stats/
```

Example:

```text
data/my_pack/norestages/entity_stats/entity_ranks.json
```

## Combining Ranks With Stat Changes

Entity ranks can be combined with normal entity stat changes.

Example:

```json
{
  "rules": [
    {
      "entity": "minecraft:wither_skeleton",
      "rank": "my_pack:rank_2",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "set",
          "value": 80.0
        },
        "minecraft:generic.attack_damage": {
          "operation": "multiply",
          "value": 1.5
        }
      }
    }
  ]
}
```

This makes wither skeletons stronger and marks them as rank 2 enemies.

## Stage-Gated Entity Ranks

Entity rank rules can be tied to a stage.

Example:

```json
{
  "rules": [
    {
      "entity": "minecraft:ravager",
      "rank": "my_pack:rank_3",
      "stage": "my_pack:hardmode",
      "scope": "global"
    }
  ]
}
```

Before the stage is active, the rank rule does not apply.

After the stage is active, ravagers are treated as rank 3 enemies.

## Inline Entity Ranks In A Stage

Entity rank rules can also be placed inside a stage file.

Example:

```json
{
  "scope": "global",
  "triggers": [
    {
      "type": "command",
      "id": "my_pack:hardmode"
    }
  ],
  "effects": [
    {
      "type": "set_rank",
      "rank": "my_pack:rank_1"
    }
  ],
  "entity_stats": [
    {
      "entity": "minecraft:zombie",
      "rank": "my_pack:rank_1",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "multiply",
          "value": 1.5
        }
      }
    }
  ]
}
```

Inline rules automatically use the stage and scope from the stage file unless overridden.

## Client Config

Enemy rank indicators can be toggled in the NoreStages config.

```toml
showEnemyRankIndicators = true
```

If disabled, ranks still exist, but the skull icons are not rendered above enemies.

## Debug Commands

Use this command to inspect the loaded rank setup:

```mcfunction
/norestages debug ranks
```

It shows:

- Loaded rank order
- Default rank
- Warning and deadly thresholds
- Entity rank rules

Use this command to inspect a player's current rank:

```mcfunction
/norestages debug player <player>
```

It shows:

- Local stages
- Local facts
- Local rank
- Effective rank
- NoreTeams sharing information, if present

## Example Setup

This example creates three ranks:

- `rank_0`
- `rank_1`
- `rank_2`

Zombies are warning enemies at rank 0.

Skeletons are deadly enemies at rank 0.

After the player reaches rank 1, zombies no longer show an icon, and skeletons show the warning icon.

### Rank File

```json
{
  "default": "my_pack:rank_0",
  "warning_difference": 1,
  "deadly_difference": 2,
  "ranks": [
    "my_pack:rank_0",
    "my_pack:rank_1",
    "my_pack:rank_2"
  ]
}
```

### Entity Rank File

```json
{
  "rules": [
    {
      "entity": "minecraft:zombie",
      "rank": "my_pack:rank_1"
    },
    {
      "entity": "minecraft:skeleton",
      "rank": "my_pack:rank_2"
    }
  ]
}
```

### Rank Stage

```json
{
  "scope": "local",
  "triggers": [
    {
      "type": "tag",
      "tag": "my_pack:rank_1"
    }
  ],
  "effects": [
    {
      "type": "set_rank",
      "rank": "my_pack:rank_1"
    }
  ]
}
```

## Notes

Enemy ranks are only visual warnings.

They do not:

- Change mob health
- Change mob damage
- Prevent combat
- Block spawning
- Lock boss fights

Use entity stats, spawn rules, restrictions, and stages for those systems.

Enemy ranks are best used alongside those systems so players can tell when an enemy belongs to a later progression tier.