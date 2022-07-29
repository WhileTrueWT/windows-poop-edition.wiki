(WORK IN PROGRESS)

This page documents the global functions and variables created by `system.lua` for use in Windows PE programs.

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
- `color`: The color. Defaults to rgb(255, 255, 255, 255) (solid white).

## outline(x, y, width, height, color)
Draws a rectangular outline with the specified dimensions.

Arguments:
- `x`: The X position
- `y`: The Y position
- `width`: The width
- `height`: The height
- `color`: The color. Defaults to rgb(0, 0, 0, 255) (solid black).

## text(str, x, y, color, width)
Draws text.

Arguments:
- `x`: The X position
- `y`: The Y position
- `color`: The color of the text. Defaults to rgb(25, 25, 25

# Sound

## sound(path)
Plays the audio file from the specified path. The file is imported as a LOVE Source if it hasn't been already.

Arguments:
- `path`: The path to the audio file.