
[Table of Contents](https://github.com/Seabass-PE/SpritePile2_Documentation/wiki)

# Performance - Canvas Size
The size of your canvas directly affects performance. It is biggest factor in terms of performance issues so be sure to read this section carefully!

## Recommended Canvas Size
A canvas size between **4x4x1** and **128x128x128** is recommended if you want to experience SpritePile 2.0 with no hiccups. For some users **256x256x256** may not be too much of an issue.

## Limitations
The main problem with using a massive canvas is that we have multiple layers (images) which requires a lot of memory. Beyond the canvas that you are drawing on each layer has to be drawn in the preview window. 

To prevent users from crashing SpritePile due to a lack of memory, I have set a maximum size of **1024x1024x1024**.

You'll see the same performance issues if you draw on a 4096x4096 canvas in any commercial art software. Of course those tools are made by much larger teams...

## Memory Usage
I'll list here approximately how much memory is required for various canvas sizes.
+ **32x32x32** --- 0.13 MB
+ **64x64x64** --- 1.04 MB
+ **128x128x128** --- 8.38 MB
+ **256x256x256** --- 67.1 MB
+ **512x512x512** --- 536.87 MB
+ **1024x1024x1024** --- 4294.96 MB

These memory estimations are not including the additional overhead of the memory used by the software itself. Most of if not all of it is saved to GPU memory as well to improve performance (this can be toggled off by disabling vertex freezing in the performance settings).