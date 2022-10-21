<!DOCTYPE html>
<html>1

<body class="stackedit">
  <div class="stackedit__html"><p><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki">Table of Contents</a></p>
<h1 id="export---slices">Export - Slices</h1>
<p>This is the primary 2D export option. When rendering sprite stacks you will need to draw each layer independently while moving each layer further up on the y axis.</p>
<p><img src="https://i.imgur.com/Ygqffxz.png" alt="enter image description here"></p>
<p>Each of these layers are stacked and rotated to create the 2.5D effect we’ve come to love.</p>
<p><img src="https://i.imgur.com/7aDtctr.png" alt="enter image description here"><br>
Slices also provide an easy solution to cross compatibility between various voxel/sprite stacking tools.</p>
<h2 id="png-sequence">PNG Sequence</h2>
<p>This will export a series of PNG files that will each contain an individual layer.<br>
<img src="https://i.imgur.com/ZM1A1F1.png" alt="enter image description here"></p>
<h3 id="include-empty-layers">Include Empty Layers</h3>
<p>By default this feature is disabled to easily remove empty layers from the export. If you leave it enabled it will export empty layers.</p>
<h3 id="create-folder">Create Folder</h3>
<p>When the PNG sequence is created the files will be placed into a new folder with the same name as the PNG files.</p>
<h2 id="sprite-sheet">Sprite Sheet</h2>
<p>This will export the sprite stack as a single sprite sheet. If the max texture size is reached then the remaining layers will be exported into additional files.<br>
<img src="https://i.imgur.com/cqQtsl3.png" alt="enter image description here"></p>
<h3 id="include-empty-layers-1">Include Empty Layers</h3>
<p>By default this feature is disabled to easily remove empty layers from the export. If you leave it enabled it will export empty layers.</p>
</div>
</body>

</html>
