# The sGui API
The sGui API is a sPhone recommended GUI API.
To use it, you first have to initialise your current viewport.
To do that write
```lua
local app = sgui.create( <Window, term.current() or term.native()> , <optional background colour> , <optional. Write anything here to disallow termination>
```

Once you have the sgui object, it opens up the following methods:

## Item management

```lua
app.deleteItem(itemId) --Add button, add input or add label return the item ID
```

## Buttons

```lua
app.addButton(x, y, text, callback, _backgroundColour, _textColour) --Returns button id, useful for altering or removing
```

The callback can be any function that gets called when the button is pressed.

```lua
app.alterButton(itemId, _newX, _newY, _newText, _newCallback, _newBackgroundColour, _newTextColour) --Changes the object properties
```

## Labels

Labels are text boxes without any callbacks.

```lua
app.addLabel(x, y, text, _backgroundColour, _textColour) --Returns item ID
```

```lua
app.alterLabel(itemId, _newX, _newY, _newText, _newBackgroundColour, _newTextColour)
```
## Inputs

Inputs are text input boxes. You can confirm them with either enter or clicking off /Queues event so button clicks count!/

```lua
app.addInput(x, y, width, _replacementCharacter, _placeholder, _acceptCallback, _backgroundColour, _textColour, _placeholderColour) --Replacement character can  be set to change how characters display. Calling this returns item ID
```

```lua
app.alterInput(itemID, _newX, _newY, _newWidth, _overwriteText, _newReplacement, _newPlaceholder, _newCallback, _newBackgroundColour, _newTextColour, _newPlaceholderColour
```

```lua
app.getInput(itemID) --Returns what is currently written in the input box of itemID. Ignores placeholders
```
## Special functions

```lua
app.redraw() --Forces the redraw of screen
```

```lua
app.exit() --Can be used to exit if you disabled termination. Recommended
```

## Message boxes (very basic, will extend)

```lua
app.alert(text, _titleText, _titleTextColour, _borderColour, _middleColour, _middleTextColour, _okButtonBackgroundColour, _okButtonTextColour)
```

## A function to make it all start running

```lua
app.go()
```

## IMPORTANT NOTES:
Arguments starting with _ are optional. Use false to keep them at default values.


## API written & maintained by Rahph
