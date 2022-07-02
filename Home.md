![welogo](https://image.modcdn.io/members/f32c/2417046/profile/pr.jpg)
# Welcome to the Eco-WorldEdit wiki!

## Commands
### Information
```
/worldedit (/we) | Display available commands
/we version (/weversion) | for debugging gives you the current version when reporting bugs
```
### Navigation
```
/upme <amount> | Teleports you up in the air.
```
### Selection
```
/wand | Gives you the World Edit selection tool (left and right click to select an area).
/rmwand | Remove wand.
/setpos1 | Set first position to where you are standing.
/setpos2 | Set second position to where you are standing.
/selClaim | Select current claim where player stands on ground level.
/addclaim | Add current claim where player stands to the selection.
/expclaim | Expands selection to include amount of claims in given direction or where player looking.
/reset | Resets First and Second positions
/expand <amount> <direction> | Resizes the selection in the direction where you are looking at
/reduce <amount> <direction> | opposite of expand
/shift <amount> <direction> | move selection
/distr | Show information about current selection
```
### Region operations
```
/set <blocktype> | Set the selection to the desired <blocktype>.
/we delete (/del) | Clear selected area. Same as /set Empty
/move <amount> <direction> | move blocks in selection
/replace <replaceBlock>, <desiredBlock> | Lets you replace a specific block of a selection with a desired block.
/replace <desiredBlock> | Replace everything except air with desired block
/walls <blocktype> | Creates a wall inside the selection.
/stack <amount> <direction> [offset] | "Stacks" the current selection
/undo | Revert the last command. Can undo up to 10 commands
```
### Clipboard
```
/copy | Copies a selection to clipboard.
/cut | Copies a selection to clipboard and Clear selected area.
/paste | Pastes a copied selection from clipboard.
/rotate <degree> | Rotate the clipboard
/import <file> | Import Blueprint file into clipboard
/export <file> | Export the clipboard into a Blueprint file
```

## Support Eco versions:
| WE version|type|Eco version|
|----------|:-------------:|------:|
| 2.1.1|Release|9.4.x- 9.5.x|
| 2.1.0.1|BugFix|9.4.x|
| 2.1.0|Release|9.4.x|
| 2.0.2|Release|9.2.0 - 9.3.x|
| 2.0.1|Release|9.2.0 - 9.3.x|
| 1.0.1|Release|9.0.0 - 9.3.x|