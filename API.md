(WORK IN PROGRESS)

This page documents the global functions and variables created by `system.lua` for use in Windows PE programs.

Notes:
- All colors are defined as an array of 4 numbers in the range 0-1 that describe the R, G, B, and Alpha values of the color. This matches how colors are defined in LÖVE.

# Variables and Tables

## systemVersion
Contains the current version of Windows PE as a string.

## displayWidth, displayHeight
The dimensions of Windows PE's display. Usually the dimensions of the user's screen when in fullscreen, or the size of the window when in windowed mode, which is by default 1280 by 720.

# Graphics

## rect(x, y, width, height, color)
Draws a filled rectangle with the specified dimensions.

Arguments:
- `x`: The X position
- `y`: The Y position
- `width`: The width
- `height`: The height
- `color`: The color. Defaults to {1, 1, 1, 1} (solid white).

## outline(x, y, width, height, color)
Draws a rectangular outline with the specified dimensions.

Arguments:
- `x`: The X position
- `y`: The Y position
- `width`: The width
- `height`: The height
- `color`: The color. Defaults to {0, 0, 0, 1} (solid black).

## text(str, x, y, color, width)
Draws text.

Arguments:
- `x`: The X position
- `y`: The Y position
- `color`: The color of the text. Defaults to {0.1, 0.1, 0.1}.

## button(label, action, x, y, width, height, color, textColor, hasOutline, tint)
Draws a button that performs an action when clicked.
Yes, these parameters are kind of a mess.

Arguments:
- `label`: The text to be displayed on the button
- `action`: A function that is called when the button is clicked.
- `x`: The X position
- `y`: The Y position
- `width`: The width of the button
- `height`: The height of the button
- `color`: Either a table describing a solid color, or a path to an image file to use for the button.
- `textColor`: The color to use for the button's label. Defaults to {0.1, 0.1, 0.1}.
- `hasOutline`: A boolean describing whether or not the button is drawn with an outline. Defaults to true.
- `tint`: A color that the button will be tinted if an image is used for the `color` argument.

# Windows, Message Boxes, Screens

## err = openWindow(path, arg)

Loads and executes a program (Lua file) and opens a new window for the program.

Arguments:
- `path`: The path to the Lua file
- `arg`: An optional argument to pass to the program. This could be a file that the program will open, etc.

Returns:
- `err`: If the program fails to open, this is a string containing an error message. Otherwise, this value is nil. 

## closeWindow(id, force)

Signals a program to exit and closes its window. If the program has a `window.close` function and it returns a truthy value, the program will not close (unless the `force` parameter is set).

Arguments:
- `id`: The ID of the process to close. Defaults to the process that calls this function.
- `force`: If this argument is true, the process will be forcefully closed regardless of whether or not its `window.close` function returns true.

## showWindow(id)

Causes the window with the specified ID to become visible.

Arguments:
- `id`: The ID of the window to show.

## hideWindow()

Causes the calling window to become hidden.

## messageBox(title, text, buttons, type)

Displays a message box. Note that this does not block the calling chunk in any way; after this function is called, execution will immediately continue as usual.

Also note that the message box will not be closed until `closeMessageBox()` is manually called.

Arguments:
- `title`: The title of the message box. Defaults to "Windows".
- `text`: The main text to display on the message box. Defaults to "" (an empty string).
- `buttons`: A table describing the buttons to display on the message box and the actions they perform. If nil, defaults to a single button labelled "OK" which simply closes the message box. The table is structured as an array of tables, each of which is structured as follows:
- - `{text, action}`
- - `text`: The label to display on the button.
- - `action`: A function that is called when the user clicks this button.
- `type`: A string describing the type of message box, which determines its associated sound and icon. May either be a path to a custom sound file, or one of the following:
- - `default` (the default if `type` is left as nil)
- - `critical`
- - `exc` (exclamation)
- - `ast` (asterisk)

## closeMessageBox()

Closes the current message box.

## textInput(title, onfinish)

Displays a text input box where the user can input a string.

Arguments:
- `title`: The prompt text to display on the text input box.
- `onfinish`: A function that, when the user finishes entering text, is called with one argument: the text that was entered.

## fileInput(onfinish, startdir)

Displays a file input box where the user can select a file to open.

Arguments:
- `onfinish`: A function that, when the user selects a file, is called with one argument: the path to the selected file.
- `startdir`: The directory that the file selection menu starts from. Defaults to "user/".

## fileSaveInput(onfinish, startdir)

Displays a file input box where the user can enter a path to save a file to.

Arguments:
- `onfinish`: A function that, when the user enters a file path, is called with one argument: the path that was selected.

## selectColor(onfinish)

Prompts the user to select a color. Currently provides a rather intuitive user interface; maybe someday that will change.

Arguments:
- `onfinish`: A function that, when the user selects a color, is called with one argument: a table representing the color (in the format LÖVE uses).

## 

## open(onfinish, file, startdir)

Opens a specific file or prompts the user to select a file to open.

Arguments:
- `onfinish`: A function that, when the file to open has been determined, is called with two arguments:
- - the contents of the file,
- - the path of the file.
- `file`: The path of the file to open. If this argument is nil, the user is prompted to select a file.
- `startdir`: If a file selection box is shown, the directory that the file selection menu starts from. Defaults to "user/".

## save(dest, content, ext, onfinish)

Saves data to a specific file or prompts the user to enter a file path to save the data to.

Arguments:
- `dest`: The file path to save to.
- `content`: The data to write to the file.
- `ext`: An optional file extension (without the preceding ".") that will be appended to the file if it isn't there already.
- `onfinish`: A function that, when the file has finished being written, is called with one argument: the path of the file that was written.

## shutdown(restart)

Shuts down or restarts the system (unless there are programs refusing to close).

Arguments:
- `restart`: If this argument is true, the system will restart instead of just shutting down.

## copy(type, data)

Copies text or a file to Windows PE's internal clipboard.

Arguments:
- `type`: The type of data being copied:
- - `text`: Plain text.
- - `file`: A file.
- - `dir`: A directory.

## bool = isWindowOpen()

Gets whether any window is currently active.

Returns:
- `bool`: true if any window is active, false otherwise.

## bool = isMessageBoxShowing()

Gets whether there is any message box currently showing.

Returns:
- `bool`: true if any message box is showing, false otherwise.

## bool = isTextInputShowing()

Gets whether there is any text input box (or file input box etc, despite the naming) showing.

Returns:
- `bool`: true if any text input box is showing, false otherwise.

# Sound

## sound(path)
Plays the audio file from the specified path. The file is imported as a LÖVE Source if it hasn't been already.

Arguments:
- `path`: The path to the audio file.