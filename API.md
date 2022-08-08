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

## openWindow(path, arg)

Loads and executes a program (Lua file) and opens a window, or if the program is already running, show its window.

Arguments:
- `path`: The path to the Lua file
- `arg`: An optional argument to pass to the program. This could be a file that the program will open, etc.

# Sound

## sound(path)
Plays the audio file from the specified path. The file is imported as a LÖVE Source if it hasn't been already.

Arguments:
- `path`: The path to the audio file.