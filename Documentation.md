# Usage
1. Download fabric (See [this](https://docs.fabricmc.net/players/installing-fabric) for instructions)
2. Download the mod from [the releases page](https://github.com/RedstoneTools/redstonetools-mod/releases) or from [modrinth](https://modrinth.com/mod/redstone-tools)
3. Download [Fabric API](https://modrinth.com/mod/fabric-api), [MaLiLib](https://modrinth.com/mod/malilib) and [MaLiLib API](https://modrinth.com/mod/malilib-api) (If you are installing this on a server you don't need MaLiLib/MaLiLib API)
4. Put the downloaded mods in your mods folder

# Macros
One of Redstone Tools' biggest features is the macro system it adds. The macro system allows users to increase their productivity by allowing users to press a keybind to quickly run a command or list of commands. Below is a guide on how to get started using macros.

## The Macro Menu
To add, edit, delete, disable/enable or simply inspect macros, you have to open the macro menu. To do this, open the main menu (escape) and go to `Options... -> Controls... -> Macros...`, use the keybind, or simply run `/edit-macros`. Once you're in the macro menu you'll be able to:
- Edit macros by clicking the `Edit` button next to the macro you want to edit.
- Delete macros by clicking the `Remove` button to the macro you want to delete.
- Create a new macro by clicking the `Add macro` button.
- Drag and drop a .txt file to add the contents of the .txt file as a new macro

## The Macro Edit Screen
Once you're editing a macro you'll have the option to change its name, keybind, commands, and its muted and enabled status. You can also use advanced keybind settings by clicking its icon next the hotkey.

<br>

# Gamerules
Redstone Tools adds gamerules to help users configure their worlds just the way they like them, below is a list of all gamerules added by Redstone Tools and what they do.

### `doContainerDrops`
Whether or not containers should drop their items when they're broken, defaults to true.

Note: on 1.21.11 and above its `redstonetools:do_container_drops`

<br>

# Options
Redstone Tools has a few configurable options. Below is a list of these options.

## Chat

### Variable begin string
The string that is used to denote the start of a variable

<br>

### Variable end string
The string that is used to denote the end of a variable

<br>

### Math begin string
The string that is used to denote the start of a math expression

<br>

### Math end string
The string that is used to denote the end of a math expression

<br>

### First world entry
Runs the first time you join a world/server in this session

<br>

### World entry
Runs every time you join a world/server

<br>

### Dimension change
Runs every time you change dimension

## General

### Hotkey to open menu
When pressing this hotkey, will open the config menu, defaults to V+C

<br>

### Improved command suggestions
When typing "/give @s redstblock" in chat, with this disabled it will give no suggestions (default behaviour, or "prefix matching"), but with
this enabled it will give "**redst**one_**block**" as a suggestion (so called "fuzzy matching"), defaults to true.

<br>

### Airplace outline
Whether to show the block outline when airplace is enabled, defaults to true.

<br>

### Bigdust size
How tall the redstone dust hitbox should be when bigdust is enabled. Can be from 0 (flat) to 16 (full block), defaults to 3.

## Toggles

### Airplace
Whether or not to enable Airplace. Triggering the hotkey will toggle Airplace.

<br>

### Autodust
Whether or not to enable Autodust. Triggering the hotkey will toggle Autodust.

<br>

### Autorotate
Whether or not to enable Autorotate. Triggering the hotkey will toggle Autorotate.

<br>

### Bigdust
Whether or not to enable Bigdust. Triggering the hotkey will toggle Bigdust.

<br>

### Clickcontainers
Whether or not to enable Clickcontainers. Triggering the hotkey will toggle Clickcontainers.

<br>

# Chat
Redstone tools adds some nifty features to the chat. This part assumes you have everything set to default.

## Variables
Variables allow for certain strings to be replaced with others.<br>
Note that, even though the formatting in the chatbox may not always work how you'd expect, variables will **always** be inserted into commands. <br>
Also note that variables will not work in normal chat messages.

### Rules
Given these commands have been run in order:<br>
`/clientdata set gm gamemode`<br>
`/clientdata set s say`<br>
`/clientdata set var \'gm'`<br>
`/clientdata set m turnOn`<br>
`/clientdata set toggleMacro macro \'m'`<br>

If the literal string `'gm'` is found in a command, it will get replaced by its value<br>
`'gm' creative` -> `gamemode creative`

You can escape variables by using a backslash (`\`)<br>
`\'gm' creative` -> `'gm' creative`

You can stack variables<br>
`'var' creative` -> `gamemode creative`<br>

If you make a macro M that executes `/'var' creative`, then do `/clientdata set var \'s'`, running M will execute `/say creative`[^1]. If you then do `/clientdata set var \'gm'`, running M will execute `/gamemode creative`[^2].

## Math

You can do math expressions<br>
`{1 + 3}` -> `4`<br>
It supports `+`, `-`, `*`, `/`, `^` and parentheses. Spaces don't matter

You can use variables with commands<br>
Given these commands have been run in order:<br>
`/clientdata set x 2`<br>
`/clientdata set y 4`<br>
`/clientdata set addXY {\'x' + \'y'}`<br>

Now, doing `/g stone 'addXY'` will give you 6 stone<br>
If you now do `/clientdata set x 4`, running `/g stone 'addXY'` will give you 8 stone

## If statements
Say you want to put this into macros
```java
/print hello!
if (condition) {
    /print true
} else {
    /print false
}
/print whats up
```
You could do the following

macro setConditionTrue:
```
/clientdata set condition macro onTrue
```
macro setConditionFalse:
```
/clientdata set condition macro onFalse
```
macro onTrue:
```
/print true
```
macro onFalse:
```
/print false
```
macro whatever
```
/print hello
/'condition'
/print whats up
```
Now, if you run /macro setTrue and then /macro whatever, it'll print
```
hello!
true
whats up
```
If you do /macro setFalse and then /macro whatever, it'll print
```
hello!
false
whats up
```

You can do else if too
```java
if (condition1) {
    /print condition is true
} else if (condition2) {
    /print condition2 is true
} else {
    /print both are false
}
```
By just rewriting it a bit
```java
if (condition1) {
    /print condition1 is true
} else {
    if (condition2) {
        /print condition2 is true
    } else {
        /print both are false
    }
}
```
Or just if too
```java
if (condition1) {
    /print condition is true
}
```
By rewriting it again
```java
if (condition1) {
    /print condition is true
} else {
    
}
```

<br>

# Commands
Redstone Tools adds a bunch of commands to improve productivity. Below is a list of the names of all commands added by Redstone Tools and what they do.

## Basic commands

### `/print <text>`
Client side - Since v3.1.0<br>
Prints something to the chat.

#### **text**
What to print

<br>

### `/clientdata <set|delete> <name> <value>`
Client side - Since v3.1.0<br>
See [variables](#variables)

#### **name**
The variable of the name.

#### **value**
What to set the variable to.

<br>

### `/macro <macro>`
Client side<br>
Runs a macro.

#### **macro**
The name of the macro to run.

<br>

### `/m <macro>`
Client side - Since v3.1.0<br>
Runs a macro.

#### **macro**
The name of the macro to run.

<br>

### `/rst`
Client side - Since v3.1.0<br>
Opens the settings menu.

<br>

### `/quicktp [<distance=50.0>] [<throughFluids=false>] [<resetVelocity=true>]`
Server and client side<br>
Teleports you `distance` blocks in the direction you're looking or to the block you are looking at if it's closer.

If after 10 seconds it is still calculating where you should end up, it will cancel the teleport. 

#### **distance**
The distance to teleport you in blocks, defaults to 50.0.

#### **throughFluids**
Whether to teleport to a fluid you're looking at if it's closer than `distance`, will let you teleport through fluids if set to true, defaults to false.

#### **resetVelocity** - Since v3.0.0
Whether to reset your velocity to 0 after teleporting, defaults to true.

<br>

### `/base <number> <toBase>`
Server and client side<br>
Converts a number to a different base and outputs it.

#### **number**
The number to convert, e.g. 0b1001, 0xffe2, 0o25, 0d123 or 123.

#### **toBase**
The base to convert `number` to, e.g. 10.

<br>

### `/reach <block|entity|reset> <distance>`
Server and client side - Since v3.0.0<br>
Changes your default reach.

#### **distance**
The distance in blocks to set your block and entity reach to.

<br>

### `/g <item> [<count=1>]`
Server and client side - Since v3.0.0<br>
Shorthand for the vanilla /give @s.

#### **item**
The item to give.

#### **count**
The amount to give, defaults to 1.

<br>

### `/copystate`
Server side<br>
Gives you an exact copy of the block you're looking at including it's NBT data.

<br>

### `/colored [<blockType=wool>]`
Server side<br>
Gives you a block of the specified type with the color of the block you're looking at.

#### **blockType**
The block type. Can be concrete, glass, terracotta or wool.

<br>

### `/ssb [<signalStrength=15>] [<block=auto>]`
Server side<br>
Gives you a container that outputs the specified signal strength.

#### **signalStrength**
The signal strength the barrel should output, defaults to 15.

#### **block**
The container type to give you, defaults to auto meaning it'll be a barrel.

<br>

### `/itembind [<reset>]`
Server side<br>
Binds the next command you run to the item you're holding.

#### **reset**
If true, will remove the currently bound item.

<br>

### `/component [<target>]`
Server side - Since v3.1.0<br>
Shows the item components of the item in your main hand.

#### **target**
Whose main hand to use.

<br>

### `/pin <add|remove|list|turn|pulse|toggle>`
Server side - Since v4.0.0<br>

- `/pin add <name>` lets you click a lever to add it as an input pin that you can toggle with commands
- `/pin remove <name>` removes the pin but does not remove the lever
- `/pin list` lists your pins
- `/pin turn on|off <name>` turns the pin's lever on or off
- `/pin pulse on|off <name> <ticks>` pulses a pin, ie changes its state to the wanted one for `<ticks>` amount of
  redstone ticks and after that flips the state back
- `/pin toggle <name>` toggles a pin's state

<br>

### `/slab [<type>]`
Server side - Since v4.0.0<br>

Gives the player an upside-down slab of specified type

#### **type**
Slab type to give an upside-down slab of, defaults to the type of slab that is in your hand, or otherwise smooth stone

<br>

## Toggles

For toggles that have settings (Currently `/airplace` and `/bigdust`) their settings can be found in the config menu, accessible by pressing the `Hotkey to open menu` hotkey

### `/airplace`
Client side<br>
Lets you place blocks in the air if there is no block in reach.

<br>

### `/bigdust`
Client side<br>
Makes the redstone dust hitboxes bigger.

<br>

### `/autodust`
Server side<br>
Automatically places redstone dust on colored blocks such as wool and glass that you place.

<br>

### `/autorotate`
Server side<br>
Automatically rotates rotatable blocks by 180 degrees.

<br>

### `/clickcontainers`
Server side - Since v3.0.0<br>
Increases the level of cauldrons and composters by one when right-clicking them with an empty hand.

<br>

## WorldEdit Extensions
### `//colorcode <color> [<onlyColor=all>]`
Server side<br>
Converts all colored blocks such as wool and glass in your selection to the given color.

#### **color**
The color to convert the selected blocks to.

#### **onlyColor**
If set will only color the blocks with this color. For example, if `onlyColor` is red only red blocks will be recolored.

<br>

### `//rstack [<count=1>] [<direction=me>] [<offset=2>] [<moveSelection=false>]`
Server side<br>
Stacks your selection with a custom distance.

#### **count**
The amount of times to stack your selection, defaults to 1.

#### **direction**
The direction to stack your selection in, defaults to me (the direction you're looking in).

#### **offset**
The offset between copies. 1 means 0 air gaps in between, 2 means one air gap in between, defaults to 2.

#### **moveSelection** - Since v3.1.0
Whether or not to move the selection to the last pasted position.

<br>

### `//minsel`
Server side<br>
Minimizes your selection by removing surrounding layers consisting of only air. Note that this might not work with some selection visualisers like //drawsel.
<br>

### `//read [<offset=2>] [<onBlock=redstone_lamp[lit=true]>] [<toBase=10>] [<reverseBits=false>]`
Server side<br>
Interprets your selection as a binary number and outputs it. First position is the MSB.

#### **offset**
The offset between tested blocks, defaults to 2.

#### **onBlock**
The block that represents a 1 bit. Otherwise, if it doesn't match, it will be a 0 bit, defaults to redstone_lamp[lit=true] (a lit redstone lamp).

#### **toBase**
The base to output the value of the binary number in, defaults to decimal.

#### **reverseBits**
Whether the bits are in reverse, defaults to false.

### `//that [<mask>] [<-d|-dd|-ddd>]`
Server side - Since v4.0.0<br>
Selects the build you're looking at. More specifically, it tries to select the smallest cuboid containing all connected blocks (according to mask) starting from whatever block you're looking at.

The diagonal connectivity check flags may change in the future. Each level includes the previous ones.

#### **mask**
WorldEdit mask to use, defaults to `#existing`

### `//find <mask>`
Server side - Since v4.0.0<br>
Search the selected region for a specific WorldEdit material mask.

#### **mask**
WorldEdit mask to use

### `//signsearch [regex]`
Server side - Since v4.0.0<br>
Search a selected region for signs that match a provided regex.

#### **regex**
Regex to search for

### `//selstack <push|pop|clear|show>`
Server side - Since v4.0.0<br>

- `//selstack push` pushes your selection points onto a stack (and clears your current selection)
- `//selstack pop` clears your selection and restores a previous one from the stack
- `//selstack clear` clears the stack itself
- `//selstack show` shows you what's on the stack
  To be clear, `//selstack` never changes any blocks, it only operates on your selection just like the selection wand or
  `//pos1` and `//pos2` do.

# WorldEdit helper

This gives you a scoreboard containing your selection's corners, volume and dimensions.

[^1]: `/'var' creative` -> `/'s' creative` -> `/print creative`
[^2]: `/'var' creative` -> `/'gm' creative` -> `/gamemode creative`