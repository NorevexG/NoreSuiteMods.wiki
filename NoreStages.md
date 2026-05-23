# NoreStages
NoreStages is a datapack-driven progression mod. Modpack Creators can define global and local stages that unlock or restrict content.  Stages can control recipes, item use, block breaking, dimension access, mob stats, mob drops, spawn rules, raid/patrol gates, commands, attributes, and optional quest integration.

NoreStages is designed for progression-heavy packs where the world, enemies, and player capabilities change as milestones are completed.

## Main Systems

### Global Stages

Global stages affect the entire server or world.

They are useful for things like:

- Unlocking dimension access
- Changing mob stats globally
- Enabling new mob spawns
- Changing mob drops
- Allowing raids, patrols, or village sieges
- Running server-wide commands

### Local Stages

Local stages affect a specific player or, when NoreTeams is installed, that player's team.

They are useful for things like:

- Unlocking recipes for a player or team
- Granting player attributes
- Allowing item use
- Allowing block breaking
- Unlocking quests
- Running player-specific commands

### Entity Stats

Entity stat rules let datapacks change mob attributes when entities spawn.

Examples include:

- Setting a boss to a fixed health value
- Multiplying a mob's health
- Adding armor or attack damage
- Giving mobs potion effects
- Giving mobs one random effect from a list

### Integrations

NoreStages has optional support for:

- JEI
- FTB Quests
- NoreTeams
- NoreQuest

The mod can still run without these optional dependencies.