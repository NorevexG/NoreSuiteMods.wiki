# Entity Stats

Entity stat rules let datapacks change mob attributes when entities spawn.

They can be used to:

- Set a mob's health to a specific value
- Add health, armor, damage, speed, or other attributes
- Multiply existing attributes
- Give mobs fixed potion effects
- Give mobs one random potion effect from a list
- Scale bosses or difficult mobs behind progression stages

Entity stat rules are loaded from:

```
data/<namespace>/norestages/entity_stats/
```

Example:

```
data/my_pack/norestages/entity_stats/entity_stats.json
```

## File Structure

Each entity stat file contains a `rules` array.

A single file can contain many entity stat rules:

```
{
  "rules": [
    {
      "entity": "minecraft:wither_skeleton",
      "scope": "global",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "set",
          "value": 50.0
        }
      }
    },
    {
      "entity": "minecraft:wither",
      "scope": "global",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "multiply",
          "value": 2.0
        }
      }
    },
    {
      "entity": "minecraft:blaze",
      "scope": "global",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "add",
          "value": 35.0
        }
      }
    }
  ]
}
```

Or rules can be split across multiple files:

```
entity_stats/
  wither_skeleton.json
  wither.json
  blaze.json
```

Each file still uses the same `rules` format.

```
{
  "rules": [
    {
      "entity": "minecraft:wither_skeleton",
      "scope": "global",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "set",
          "value": 50.0
        }
      }
    }
  ]
}
```

Both approaches are valid. Use one large file if you want everything in one place. Use multiple files if you prefer to organize rules by mob, boss, dimension, or stage.

## Rule Fields

### entity

The entity type affected by the rule.

```
"entity": "minecraft:wither_skeleton"
```

### scope

Entity stat rules should usually use:

```
"scope": "global"
```

Entity stats are global because mobs do not have a stable player or team owner when they naturally spawn.

### stage

Optional.

If no stage is provided, the rule is always active.

```
"stage": "my_pack:hardmode"
```

If a stage is provided, the rule only applies once that stage is active.

Example:

```
{
  "entity": "minecraft:wither_skeleton",
  "stage": "my_pack:hardmode",
  "scope": "global",
  "attributes": {
    "minecraft:generic.max_health": {
      "operation": "set",
      "value": 80.0
    }
  }
}
```

### persistent

Optional.

```
"persistent": true
```

When enabled, NoreStages reapplies the attribute rule over time.

This is useful for bosses or mobs that another mod may modify after spawning.

Use this only when needed.

## Attribute Operations

NoreStages supports three attribute operations.

### set

Sets the attribute to an exact value.

```
"minecraft:generic.max_health": {
  "operation": "set",
  "value": 50.0
}
```

Example result:

```
Wither Skeleton health becomes 50.
```

### add

Adds to the entity's current base value.

```
"minecraft:generic.max_health": {
  "operation": "add",
  "value": 35.0
}
```

Example result:

```
Blaze health is normally 20.
20 + 35 = 55 health.
```

### multiply

Multiplies the entity's current base value.

```
"minecraft:generic.max_health": {
  "operation": "multiply",
  "value": 2.0
}
```

Example result:

```
Wither health is normally 300.
300 x 2 = 600 health.
```

## Common Vanilla Attributes

Common attributes include:

```
minecraft:generic.max_health
minecraft:generic.attack_damage
minecraft:generic.armor
minecraft:generic.armor_toughness
minecraft:generic.movement_speed
minecraft:generic.knockback_resistance
minecraft:generic.follow_range
```

Modded attributes can also be used if they exist in the modpack.

If an attribute does not exist, or the entity does not support it, NoreStages skips it and logs a warning.

## Multiple Attributes

A single rule can change multiple attributes.

```
{
  "rules": [
    {
      "entity": "minecraft:zombie",
      "scope": "global",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "set",
          "value": 40.0
        },
        "minecraft:generic.attack_damage": {
          "operation": "add",
          "value": 3.0
        },
        "minecraft:generic.armor": {
          "operation": "set",
          "value": 6.0
        }
      }
    }
  ]
}
```

## Fixed Potion Effects

Entity stat rules can give mobs potion effects.

```
{
  "rules": [
    {
      "entity": "minecraft:zombie",
      "scope": "global",
      "effects": [
        {
          "effect": "minecraft:speed",
          "duration": 999999,
          "amplifier": 0,
          "visible": true,
          "show_icon": true,
          "chance": 1.0
        }
      ]
    }
  ]
}
```

### Potion Effect Fields

```
effect       The mob effect id.
duration     Duration in ticks.
amplifier    Effect level. 0 means level I.
ambient      Optional. Defaults to false.
visible      Optional. Defaults to true.
show_icon    Optional. Defaults to true.
chance       Optional. 0.0 to 1.0. Defaults to 1.0.
```

Example chance values:

```
1.0 = 100%
0.5 = 50%
0.25 = 25%
0.0 = 0%
```

## Random Potion Effects

A rule can choose one random effect from a list.

```
{
  "rules": [
    {
      "entity": "minecraft:zombie",
      "scope": "global",
      "random_effects": [
        {
          "chance": 1.0,
          "effects": [
            {
              "effect": "minecraft:speed",
              "duration": 999999,
              "amplifier": 0
            },
            {
              "effect": "minecraft:strength",
              "duration": 999999,
              "amplifier": 0
            },
            {
              "effect": "minecraft:glowing",
              "duration": 999999,
              "amplifier": 0
            }
          ]
        }
      ]
    }
  ]
}
```

In this example, every zombie receives one random effect from the list.

To make only some zombies receive an effect, lower the chance:

```
"chance": 0.25
```

This means 25 percent of affected zombies receive one random effect.

## Stage-Gated Entity Stats

Entity stat changes can be locked behind a global stage.

```
{
  "rules": [
    {
      "entity": "minecraft:skeleton",
      "stage": "my_pack:hardmode",
      "scope": "global",
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "multiply",
          "value": 2.0
        },
        "minecraft:generic.attack_damage": {
          "operation": "add",
          "value": 2.0
        }
      }
    }
  ]
}
```

Before `my_pack:hardmode` is active, skeletons spawn normally.

After `my_pack:hardmode` is active, newly spawned skeletons have doubled health and increased attack damage.

## Testing Entity Stats

After editing datapack files, run:

```
/reload
/norestages reload
```

Summon the entity:

```
/summon minecraft:wither_skeleton
```

If debug commands are enabled, look at the entity and run:

```
/norestages debug entity <entity>
```

Example selector:

```
/norestages debug entity @e[type=minecraft:wither_skeleton,sort=nearest,limit=1]
```

Expected output includes the entity's base and current attribute values.

For example:

```
max_health: base=50.0, value=50.0
Current health: 50.0/50.0
```

## Notes

- Entity stat rules apply when entities spawn.
- Existing mobs may not update unless the rule uses `persistent`.
- Entity stat rules are best used with global stages.
- Local player or team stages are not recommended for natural mob stat changes.
- For boss-style mobs, consider using `persistent: true` if another mod modifies the boss after spawn.