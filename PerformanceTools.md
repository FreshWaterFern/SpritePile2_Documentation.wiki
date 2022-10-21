<body class="stackedit">1
  <div class="stackedit__html"><p><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki">Table of Contents</a></p>
<h1 id="performance---tools">Performance - Tools</h1>
<p>Certain tools can cause SpritePile to freeze for extended amounts of times. Be sure to use the tools as recommended or be very patient. I will only include the tools that have the most performance impact.</p>
<h2 id="bucket-2d"><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki/Bucket">Bucket 2D</a></h2>
<p>Filling the canvas is not necessarily slow on its own but we have to use a method called “flood fill” which is very CPU intensive. Filling a single <strong>256x256</strong> canvas is not unreasonably slow but doing this across multiple layers simultaneously is. Using the rectangle tool to fill in an area is the more performant option.</p>
<h2 id="bucket-3d"><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki/Bucket">Bucket 3D</a></h2>
<p>This tool works very similar to its 2D counterpart except it does additional work and can flood fill vertically into other layers. This tool can be <strong>EXTREMELY</strong> slow and even cause crashes with large canvases. Be sure to save before using this on any large project.</p>
<h2 id="brush--eraser"><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki/Brush">Brush</a> / <a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki/Eraser">Eraser</a></h2>
<p>Using a large brush size and drawing across multiple layers can cause a little bit of slow down.</p>
</div>
</body>

</html>