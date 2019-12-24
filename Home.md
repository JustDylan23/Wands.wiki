# Welcome to the Wands wiki!
## Contents
- [Commands and Permissions](#commands-and-permissions)
- [Usage Wands](#usage-wands)
    - [Basic interaction](#basic-interaction)
    - [Cooldown](#cooldown)
    - [Combat](#combat)
# Commands and Permissions
_note: all commands support autocompletion to support you_
- /wands <arguments>
    - permission: wands.command
    - description: The main command for the wands plugin.
    - alias: wd
- /createwand <name>
    - permission: wands.create
    - description: Transforms held item into a wand.
    - alias: cw
- /clearwand
    - permission: wands.clear
    - description: Transforms wand into normal item.
    - alias: clw
- /bind <spell name>
    - permission: wands.bind
    - description: Binds spells to the held wand.
- /bindall
    - permission: wands.bind
    - description: Binds all spells to the held wand.
- /unbind <spell name>
    - permission: wands.unbind
    - description: Unbinds spells from the held wand.
- /unbindall
    - permission: wands.unbind
    - description:
- /tweakcooldown <spell> [integer]
    - permission: wands.tweakcooldown
    - description: Unbinds spells from the held wand.
    - alias: tc
# Usage Wands
## Basic interaction
- You can select a spell by right-clicking.
- You can select your previous spell by shift + right-click
- You can execute a spell by left-clicking
## Cooldown
- The cooldown per spell is fully customizable
- The cooldown per individual spell is calculated using the following calculation
```
cooldown = global cooldown + spell specific cooldown
```
- **When the global cooldown is set to 0 then the entire cooldown system will be disabled**
## Combat
- This plugin can in no way do any block damage to your world
- All players that have a wand can use it unless you set it to require permission.
- You can obtain a wand by using /wands get
- The damage that the wands deal is reduced by wearing armor and by enchanting it with protection
- The amount of damage that is dealth when the user wears armor is calculated using the following calculation
```
armor damage reduction = 1 - (1.75 * armor) / 100.0D
final damage = round((original damage * armor damage reduction) * 10.0D) / 10.0D
```
- The plugin doesn't calculate the damage reduction for protection on armor since Minecraft handles this.