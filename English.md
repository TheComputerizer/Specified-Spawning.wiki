# Specified Spawning

The wiki is a WIP! Not all information may be present or explained very well yet.

## TOML Format

Spawning rules for the mod are parsed via a TOML file in the config folder with the name `specifiedspawning.toml`. If you want to read an in depth explanation of the TOML format you can read about that [here](https://toml.io/en/v1.0.0) or look at [this section of the Music Triggers wiki](https://github.com/TheComputerizer/Music-Triggers/wiki/English#toml-files) since the backend parser is the same

## Layout

The config file has some global options has the top, but other than that, each rule will be placed under a separate table. The accepted rules are `group`, `spawn`, `modify`, and `remove`. Multiple of the same type of rule can be added.

## Rules

### Group

The group rule lets you assign and modify spawning groups for entities. The accepted parameters are `name`, `count`, `weight`, `peaceful`, `animal`, and `aquatic`. Here are what those do:

```
name: The name of the spawn group. This is what you will need to reference in the other rule types.
The vanilla groups can be modified by using "hostile" for mobs, "passive" for animals, "ambient" for
creatures like bats, and "aquatic" for aquatic entities like squids. Any other name will create a new
spawn group. The default name is "hostile" if this parameter is not included.

count: This is the maximum number of mobs in the group that will able to be spawned at once. The 
default is 20 for new groups or in the case of a vanilla group the normal count will be inherited if
this parameter is not included.

weight: (currently unused)

peaceful: Set to true if this group is for non hostile mobs (currently unused)

animal: Set to true if this group is for animals (currently unused)

aquatic: Set to true if this group is for aquatic mobs (currently unused)
```

### Spawn

The spawn rule allows you to add new spawn entries. Accepts all selectors. Accepts parameter the 'group' parameter and the 'jockey' subrule.

### Modify

The modify rule allows you to modify existing spawn entries. Accepts all selectors.

### Remove

The remove rule allows you to remove existing spawn entries. Accepts all selectors, but does not check for weight and spawn counts of spawn entries to remove.

## Selectors

Selectors are the conditions for your rule tables. If there are multiple of the same type of selector present under a single rule table, any of that type is allowed to pass.

### Biome

**This is a sub table** 
```
[rule]
	[rule.biome]
		biome = "minecraft:plains"
```

Determines the biome or collection of biomes for the parent rule to look for spawn entries in. If no parameters are present, this will match _all_ registered biomes. Similarly, if no biome selector is present for a rule that looks for one, that rule will also be run for _all_ registered biomes. The accepted parameters are `biome`, `matcher`, and `mod`. Here are what those do:

```
biome: The registered ID of the biome to match, such as "minecraft:plains". This must match the name
of the biome exactly to pass. This can only match with one biome. Accepts any string value.

mod: The modid of registered biome ID to match. For example, in "minecraft:plains", the modid would 
be "minecraft". This must match the modid exactly to pass. This can match with multiple biomes. 
Accepts any string value.

matcher: The registered biome ID must contain this. For example, in "minecraft:plains", matchers of
"plains", "ins", "la", "mine", "minecraft", or even just ":" would be valid. This can match with 
multiple biomes. Accepts any string value.
```

### Dimension

**This is _NOT_ a sub table**
```
[rule]
	dimension = 0
```

### Entity

**This is a sub table** 
```
[rule]
	[rule.entity]
		entity = "minecraft:skeleton"
```

Determines the entity or collection of entities for the parent rule to look for matching spawn entries of. If no parameters are present, this will match _all_ registered entities . Similarly, if no entity selector is present for a rule that looks for one, that rule will also be run for _all_ registered entities. The accepted parameters are `entity`, `matcher`, `mod`, `min_group_size`, `max_group_size`, and `weight`. Here are what those do:

```
entity: The registered ID of the entity to match, such as "minecraft:skeleton". This must match the
name of the biome exactly to pass. This can only match with one biome. Accepts any string value.

mod: The modid of registered entity ID to match. For example, in "minecraft:skeleton", the modid
would be "minecraft". This must match the modid exactly to pass. This can match with multiple 
entities. Accepts any string value.

matcher: The registered entity ID must contain this. For example, in "minecraft:skeleton", matchers
of "skeleton", "ton", "le", "mine", "minecraft", or even just ":" would be valid. This can match
with multiple entities. Accepts any string value.

min_group_size: The minimum number of mobs that will be spawned in a group when a matching spawn
entry is spawned from. Note that in the case of multiple entity selectors being present for the same
rule, this parameter will be taken from the first one even if it is not present. Accepts any integer 
value with a default of 1.

max_group_size: The maximum number of mobs that will be spawned in a group when a matching spawn
entry is spawned from. Note that in the case of multiple entity selectors being present for the same
rule, this parameter will be taken from the first one even if it is not present. Accepts any integer 
value with a default of what the min_group_size is set to.

weight: The weight of all matching spawn entries. Note that in the case of multiple entity selectors
being present for the samerule, this parameter will be taken from the first one even if it is not
present. Accepts any integer value. with a default value of 10.
```

### Gamestage

**This is a sub table** 
```
[rule]
	[rule.gamestage]
		gamestage = "stageOne"
```

### Height

**This is a sub table** 
```
[rule]
	[rule.height]
		min = 10
		max = 30
```

### Light

**This is a sub table** 
```
[rule]
	[rule.light]
		max = 3
```

## Sub Rules

A sub rule is a rule that can go in a sub table of rule or another sub table in some cases. For example, a `jockey` sub rule defined under a `modify` rule may look something like this:

```
[modify]
	[modify.entity]
		entity = "minecraft:spider"
	[modify.jockey]
		entity = "minecraft:creeper"
```

### Jockey

The jockey sub rule may be defined under any rule that accepts it as well as any sub rule that counts as an entity. As the jockey sub rule counts as an entity itself, you may define a jockey fub rule under another jockey subrule. See the full scale [example](https://github.com/TheComputerizer/Specified-Spawning/wiki/English#example) for that. The accepted parameters are `biome`, `matcher`, and `mod`. Here are what those do:

## Misc Features & Info

### Reloading

You can reload the rule file in game by running the command `/specifiedspawning reload`

### Vanilla Info Dump

Default spawn entry weights and groups sizes:
```
Zombie: weight=95 min_group_size=4 max_group_size=4
```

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
	group = "test_group"
	[spawn.entity]
		entity = "minecraft:blaze"
	[spawn.jockey]
		entity = "minecraft:skeleton"
		[spawn.jockey.jockey]
			matcher = "ghast"
```