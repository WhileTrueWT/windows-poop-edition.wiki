This page documents the global functions created by `system.lua` for use in Windows PE programs.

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


# Sound

## sound(path)
Plays the audio file from the specified path. The file is imported as a LOVE Source if it hasn't been already.

Arguments:
- `path`: The path to the audio file.