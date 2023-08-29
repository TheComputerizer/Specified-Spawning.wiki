# Specified Spawning

## TOML Format

Spawning rules for the mod are parsed via a TOML file in the config folder with the name `specifiedspawning.toml`. If you want to read an in depth explanation of the TOML format you can read about that [here](https://toml.io/en/v1.0.0) or look at [this section of the Music Triggers wiki](https://github.com/TheComputerizer/Music-Triggers/wiki/English#toml-files) since the backend parser is the same

## Layout

The config file has some global options has the top, but other than that, each rule will be placed under a separate table. The accepted rules are `group`, `spawn`, `modify`, and `remove`.