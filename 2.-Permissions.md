# Commands

### Main command
| Permission| Access to |
| --- | --- |
| `ycolorfulitems.main` | the command |
| `ycolorfulitems.main.reload` | reload subcommand|
| `ycolorfulitems.main.version` | version subcommand|

### Item name
| Permission| Access to |
| --- | --- |
| `ycolorfulitems.itemname` | the command |
| `ycolorfulitems.itemname.info` | info about held item's name, and to its tab completion |
| `ycolorfulitems.itemname.formats.*` | all formats |

### Item lore
| Permission| Access to |
| --- | --- |
| `ycolorfulitems.itemlore` | the command |
| `ycolorfulitems.itemlore.add` | add subcommand |
| `ycolorfulitems.itemlore.clear` | clear subcommand |
| `ycolorfulitems.itemlore.remove` | remove subcommand |
| `ycolorfulitems.itemlore.set` | set subcommand |
| `ycolorfulitems.itemlore.show` | show subcommand |
| `ycolorfulitems.itemlore.formats.*` | all formats |

### Edit sign
| Permission| Access to |
| --- | --- |
| `ycolorfulitems.editsign` | the command |
| `ycolorfulitems.editsign.clear` | clear subcommand |
| `ycolorfulitems.editsign.set` | set subcommand |
| `ycolorfulitems.editsign.show` | show subcommand |
| `ycolorfulitems.editsign.formats.*` | all formats |


# Formats, colors
Each command supporting input formats have multitude of permissions, so there they are:
### MiniMessage
| Permission| Access to tag(s) |
| --- | --- |
| **Colors** ||
| `ycolorfulitems.<command>.formats.color.hex` | \<#RRGGBB> |
| `ycolorfulitems.<command>.formats.color.aqua` | \<aqua> |
| `ycolorfulitems.<command>.formats.color.black` | \<black> |
| `ycolorfulitems.<command>.formats.color.blue` | \<blue> |
| `ycolorfulitems.<command>.formats.color.gold` | \<gold> |
| `ycolorfulitems.<command>.formats.color.gray` | \<gray> |
| `ycolorfulitems.<command>.formats.color.green` | \<green> |
| `ycolorfulitems.<command>.formats.color.red` | \<red> |
| `ycolorfulitems.<command>.formats.color.white` | \<white> |
| `ycolorfulitems.<command>.formats.color.yellow` | \<yellow> |
| `ycolorfulitems.<command>.formats.color.light_purple` | \<light_purple> |
| `ycolorfulitems.<command>.formats.color.dark_aqua` | \<dark_aqua> |
| `ycolorfulitems.<command>.formats.color.dark_blue` | \<dark_blue> |
| `ycolorfulitems.<command>.formats.color.dark_gray` | \<dark_gray> |
| `ycolorfulitems.<command>.formats.color.dark_green` | \<dark_green> |
| `ycolorfulitems.<command>.formats.color.dark_purple` | \<dark_purple> |
| `ycolorfulitems.<command>.formats.color.dark_red` | \<dark_red> |
| **Decorations** ||
| `ycolorfulitems.<command>.formats.decoration.bold` | \<bold>, \<b> |
| `ycolorfulitems.<command>.formats.decoration.italic` | \<italic>, \<em>, \<i> |
| `ycolorfulitems.<command>.formats.decoration.obfuscated` | \<obfuscated>, \<obf> |
| `ycolorfulitems.<command>.formats.decoration.strikethrough` | \<strikethrough>, \<st> |
| `ycolorfulitems.<command>.formats.decoration.underlined` | \<underlined>, \<u> |
| **Other** ||
| `ycolorfulitems.<command>.formats.font` | \<font> |
| `ycolorfulitems.<command>.formats.gradient` | \<gradient> |
| `ycolorfulitems.<command>.formats.keybind` | \<key> |
| `ycolorfulitems.<command>.formats.nbt` | \<nbt>, \<data> |
| `ycolorfulitems.<command>.formats.rainbow` | \<rainbow> |
| `ycolorfulitems.<command>.formats.reset` | \<reset> |
| `ycolorfulitems.<command>.formats.selector` | \<selector>, \<sel> |
| `ycolorfulitems.<command>.formats.transition` | \<transition> |
| `ycolorfulitems.<command>.formats.translatable` | \<lang>, \<tr>, \<translate> |

For the exact usage of MiniMessage go [here](https://docs.advntr.dev/minimessage/format.html)

### Legacy
| Permission| Access to code |
| --- | --- |
| **Colors** ||
| `ycolorfulitems.<command>.formats.legacy.hex` | &#RRGGBB |
| `ycolorfulitems.<command>.formats.legacy.black` | &0 |
| `ycolorfulitems.<command>.formats.legacy.dark_blue` | &1 |
| `ycolorfulitems.<command>.formats.legacy.dark_green` | &2 |
| `ycolorfulitems.<command>.formats.legacy.dark_aqua` | &3 |
| `ycolorfulitems.<command>.formats.legacy.dark_red` | &4 |
| `ycolorfulitems.<command>.formats.legacy.dark_purple` | &5 |
| `ycolorfulitems.<command>.formats.legacy.gold` | &6 |
| `ycolorfulitems.<command>.formats.legacy.gray` | &7 |
| `ycolorfulitems.<command>.formats.legacy.dark_gray` | &8 |
| `ycolorfulitems.<command>.formats.legacy.blue` | &9 |
| `ycolorfulitems.<command>.formats.legacy.green` | &a |
| `ycolorfulitems.<command>.formats.legacy.aqua` | &b |
| `ycolorfulitems.<command>.formats.legacy.red` | &c |
| `ycolorfulitems.<command>.formats.legacy.light_purple` | &d |
| `ycolorfulitems.<command>.formats.legacy.yellow` | &e |
| `ycolorfulitems.<command>.formats.legacy.white` | &f |
| **Formats** ||
| `ycolorfulitems.<command>.formats.legacy.magic` | &k |
| `ycolorfulitems.<command>.formats.legacy.bold` | &l |
| `ycolorfulitems.<command>.formats.legacy.strikethrough` | &m |
| `ycolorfulitems.<command>.formats.legacy.underline` | &n |
| `ycolorfulitems.<command>.formats.legacy.italic` | &o |
| `ycolorfulitems.<command>.formats.legacy.reset` | &r |


### PAPI
`ycolorfulitems.<command>.formats.papi` - permission to use %placeholderapi% placeholders. (They are parsed once at the command execution)