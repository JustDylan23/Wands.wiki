# Welcome to the Wands wiki!
## Contents
- [Commands and Permissions](#commands-and-permissions)
- [Usage Wands](#wands-usage)
# Commands and Permissions
- /wands <arguments>
- /createwand <name>
- /clearwand
- /bind <spell name>
- /bindall
- /unbind <spell name>
- /unbindall
- /tweakcooldown <spell> [integer]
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