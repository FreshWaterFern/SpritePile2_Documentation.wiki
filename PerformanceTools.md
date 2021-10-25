

[Table of Contents](https://github.com/Seabass-PE/SpritePile2_Documentation/wiki)

# Performance - Tools
Certain tools can cause SpritePile to freeze for extended amounts of times. Be sure to use the tools as recommended or be very patient. I will only include the tools that have the most performance impact.

## Bucket 2D
Filling the canvas is not necessarily slow on its own but we have to use a method called "flood fill" which is very CPU intensive. Filling a single **256x256** canvas is not unreasonably slow but doing this across multiple layers simultaneously is. Using the rectangle tool to fill in an area is the more performant option.

## Bucket 3D
This tool works very similar to its 2D counterpart except it does additional work and can flood fill vertically into other layers. This tool can be **EXTREMELY** slow and even cause crashes with large canvases. Be sure to save before using this on any large project.

## Brush / Eraser
Using a large brush size and drawing across multiple layers can cause a little bit of slow down.
