# Specified Spawning

The wiki is a WIP! Not all information may be present or explained very well yet.

## TOML Format

Spawning rules for the mod are parsed via a TOML file in the config folder with the name `specifiedspawning.toml`. If you want to read an in depth explanation of the TOML format you can read about that [here](https://toml.io/en/v1.0.0) or look at [this section of the Music Triggers wiki](https://github.com/TheComputerizer/Music-Triggers/wiki/English#toml-files) since the backend parser is the same

## Layout

The config file has some global options has the top, but other than that, each rule will be placed under a separate table. The accepted rules are `group`, `spawn`, `modify`, and `remove`. Multiple of the same type of rule can be added.

## Rules

### Group

The group rule lets you assign and modify spawning groups for entities. The accepted parameters are `name`, `count`, `weight`, `peaceful`, `animal`, and `aquatic`. Here are what those do

```
name: The name of the spawn group. This is what you will need to reference in the other rule types. The vanilla groups can be modified by using "hostile" for mobs, "passive" for animals, "ambient" for creatures like bats, and "aquatic" for aquatic entities like squids. Any other name will create a new spawn group. The default name is "hostile" if this parameter is not included.

count: This is the maximum number of mobs in the group that will able to be spawned at once. The default is 20 for new groups or in the case of a vanilla group the normal count will be inherited if this parameter is not included.

weight: (currently unused)

peaceful: Set to true if this group is for non hostile mobs (currently unused)

animal: Set to true if this group is for animals (currently unused)

aquatic: Set to true if this group is for aquatic mobs (currently unused)
```

### Spawn

The spawn rule allows you to add new spawn entries.

### Modify

The modify rule allows you to modify existing spawn entries.

### Remove

The remove rule allows you to remove existing spawn entries.

## Misc Features

### Reloading

You can reload the rule file in game by running the command `/specifiedspawning reload`

## Example

```
# General Config Options

# Write more things to the log. Helpful for debugging purposes. Default value is false
more_logging = true

[[group]]
	name = "test_group"
	count = 200

[[group]]
	name = "hostile"
	count = 50

[[remove]]
	[remove.entity]
		entity = "minecraft:skeleton"

[[remove]]
	[remove.entity]
		matcher = "slime"

[[modify]]
	group = "passive"
	new_group = "hostile"
	[modify.entity]
		matcher = "chicken"
	[modify.jockey]
		entity = "minecraft:villager_golem"
		[modify.jockey.jockey]
			entity = "minecraft:villager_golem"
				[modify.jockey.jockey.jockey]
					entity = "minecraft:villager_golem"

[spawn]
	new_group = "test_group"
	[spawn.entity]
		entity = "minecraft:blaze"
	[spawn.jockey]
		entity = "minecraft:skeleton"
		[spawn.jockey.jockey]
			matcher = "ghast"
```