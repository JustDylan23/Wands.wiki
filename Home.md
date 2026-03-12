# Welcome to the Wands wiki!
## Contents
- [Usage](#usage)
    - [Basic interaction](#basic-interaction)
    - [Cooldown](#cooldown)
    - [Combat](#combat)
    - [Custom Wands](#custom-wands)
- [Commands](#commands)
- [Permissions](#permissions)
# Usage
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
- **When the global cooldown is set to 0 then the entire cooldown system will be disabled**.
## Combat
- This plugin can in no way do any block damage to your world unless enabled via the plugin settings.
- All players that have a wand can use it unless you set it to require permission.
- You can obtain a wand by using /wands get.
- The damage that the wands deal is reduced by wearing armor and by enchanting it with protection.
- The amount of damage that is dealth when the user wears armor is calculated using the following calculation.
```
armor damage reduction = 1 - (1.75 * armor) / 100.0D
final damage = round((original damage * armor damage reduction) * 10.0D) / 10.0D
```
- The plugin doesn't calculate the damage reduction for protection on armor since Minecraft handles this.
## Custom Wands
- You can create your own wands by doing `/wands create <name>`.
- To add spells to this wand you can use `/wands bind <spell>`, simply let the tabcompleter autocomplete the last argument.
- You can safely rename any wand yourself or via a plugin without breaking them.
- To remove a spell you can use `/wands unbind <spell>`, the autocompleter will show the spells that are bound to the held wand

# Commands
_note: if you can't figuire out how a command woks you can rely on the error messages and autocompletion_
| Command | Permission | Description | 
|  --- | --- | --- |
| wands get [name] | wands.get.wand | Retrieve a wand. Leave out the name argument to open a virtual inventory with all wands. |
| wands getscroll <spell> | wands.get.scroll | Receive a scroll that can be applied to a wand. |
| wands spells [spell] | wands.list_spells | Get a list of all the spells, or info about a specific spell. |
| wands bind <spell> | wands.bind | Bind a spell to the held wand |
| wands unbind <spell> | wands.bind | Unbind a spell from the held wand |
| wands bindall | wands.bind | Bind all spells to the held wand |
| wands unbindall | wands.bind | Unbind all spells form the held wand |
| wands create \<name> | wands.create | Transforms the held item into a wand. The name argument supports `&` color codes, e.g.: `&cEmpire Wand`. |
| wands rename \<name> | wands.create | Renames the held wand. The name argument supports `&` color codes, e.g.: `&cEmpire Wand`. |
| wands inspect | wands.inspect | Lists all bound spells of the held wand. |
| wands update check | wands.update.check | Check for updates. |
| wands update download | wands.update.download | Download the latest update. A restart/reload will be required to automatically install it after downloading. |
| wands settings | wands.settings | Display the values of the settings. |
| wands enable | wands.settings.enable | Enable wand usage. |
| wands disable | wands.settings.disable | Completely disable all wand usage. |
| wands settings cooldown_global [amount] | wands.settings.cooldown | Adjust the cooldown that applies to all spells. Set to 0 to remove all spell cooldowns. |
| wands settings cooldown_spell <spell> [amount] | wands.settings.cooldown | Adjust the cooldown for a specific spell on top of the global cooldown. |
| wands settings restrict_usage <value: true\|false> | wands.settings.restrict | Limit wand usage to `wands.use` permission holders. |
| wands settings block_damage <value: true\|false> | wands.settings.block_damage | Toggle whether exploding spells do block damage. |
| wands settings update_notifications | wands.settings.update_notifications | Configure whether operators receive a message when a new update is available. |

# Permissions
| Permission | Description |
| --- | --- |
| wands.use | When wand usage is restricted via `/wands settings restrict_usage true`, this is the permission needed to use the wands. |
| wands.get.wand | Allow access to the `/wands get [name]` command. |
| wands.get.scroll | Allow access to the `/wands getscroll <spell>` command. |
| wands.list_spells | Allow access to the `/wands spells [spell]` command. |
| wands.bind | Allow access to the `/wands <action: bind\|unbind> <spell>` and `/wands <action: bindall\|unbindall>` commands. |
| wands.create | Allow access to the `/wands <action: create\|rename> <name>` commands. |
| wands.inspect | Allow access to the `/wands inspect` command. |
| wands.update.check | Allow access to the `/wands update check` command. |
| wands.update.download | Allow access to the `/wands update download` command. |
| wands.settings | Allow access to the `/wands settings` command. |
| wands.settings.enable | Allow access to the `/wands enable` command. |
| wands.settings.disable | Allows access to the `/wands disable` command. |
| wands.settings.cooldown | Allow access to the `/wands settings <type: cooldown_global\|cooldown_spell> [amount]` command. |
| wands.settings.restrict | Allow access to the `/wands settings restrict_usage [value: true\|false]` command. |
| wands.settings.update_notifications | Allow access to the `/wands settings update_notifications <value: true\|false>` command. |
| wands.settings.block_damage| Allow access to the `/wands settings block_damage <value: true\|false>` command. |