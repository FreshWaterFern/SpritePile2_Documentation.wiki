<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Canvas Size</title>
  <link rel="stylesheet" href="https://stackedit.io/style.css" />
</head>

<body class="stackedit">
  <div class="stackedit__html"><p><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki">Table of Contents</a></p>
<h1 id="performance---canvas-size">Performance - Canvas Size</h1>
<p>The size of your canvas directly affects performance. It is biggest factor in terms of performance issues so be sure to read this section carefully!</p>
<h2 id="recommended-canvas-size">Recommended Canvas Size</h2>
<p>A canvas size between <strong>4x4x1</strong> and <strong>128x128x128</strong> is recommended if you want to experience SpritePile 2.0 with no hiccups. For some users <strong>256x256x256</strong> may not be too much of an issue.</p>
<h2 id="limitations">Limitations</h2>
<p>The main problem with using a massive canvas is that we have multiple layers (images) which requires a lot of memory. Beyond the canvas that you are drawing on each layer has to be drawn in the preview window.</p>
<p>To prevent users from crashing SpritePile due to a lack of memory, I have set a maximum size of <strong>1024x1024x1024</strong>.</p>
<p>You’ll see the same performance issues if you draw on a 4096x4096 canvas in any commercial art software. Of course those tools are made by much larger teams…</p>
<h2 id="memory-usage">Memory Usage</h2>
<p>I’ll list here approximately how much memory is required for various canvas sizes.</p>
<ul>
<li><strong>32x32x32</strong> — 275 MB</li>
<li><strong>64x64x64</strong> — 279 MB</li>
<li><strong>128x128x128</strong> — 322 MB</li>
<li><strong>256x256x256</strong> — 660 MB</li>
<li><strong>512x512x512</strong> — 3,355 MB</li>
<li><strong>1024x1024x1024</strong> — 18,756 MB</li>
</ul>
<p>These memory estimations are not including the additional overhead of the memory used by the software itself. Most of if not all of it is saved to GPU memory as well to improve performance (this can be toggled off by disabling vertex freezing in the performance settings).</p>
</div>
</body>

</html>