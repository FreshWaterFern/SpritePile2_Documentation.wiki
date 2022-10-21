<!DOCTYPE html>
<html>1

<body class="stackedit">
  <div class="stackedit__html"><p><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki">Table of Contents</a></p>
<h1 id="export---obj">Export - OBJ</h1>
<p>This is the primary 3D export option. The OBJ file format is easy to convert to other formats thanks to tools like Blender. It also works without any changes with a lot of 3D tools.</p>
<h2 id="up-axis">Up Axis</h2>
<p>It is an unfortunate truth that programmers like to reinvent the wheel and due to this many tools choose either the Y or the Z axis to be used for verticality. Unity for example uses the Y axis for verticality while Blender uses the Z axis. This setting will export the model with the preferred axis being used for verticality.</p>
<h2 id="x-mirroring">X-Mirroring</h2>
<p>Mirroring a 3D object is sometimes necessary for various game engines/tools. For Blender the x-axis should be mirrored because by default the x-axis will be flipped otherwise.</p>
<p><img src="https://i.imgur.com/DkQNk5t.png" alt=""></p>
<h2 id="optimize-triangle-count">Optimize Triangle Count</h2>
<p>This setting is recommended if you intend on using this model in any realtime application such as a video game. There really is no reason to disable this option unless you really need the model in its unoptimized format.</p>
<p><img src="https://i.imgur.com/BiqxJvL.png" alt="enter image description here">The <strong>good</strong> model is optimized while the <strong>yucky</strong> model is not. You can see that each voxel on the <strong>yucky</strong> model is rendered and has all 6 faces. The <strong>good</strong> model groups voxels that are the same color into larger cubes to reduce the number of triangles/faces. This method of optimization is called <strong>Seabass³</strong>.</p>
<p>Here’s another look at what the optimization does. You can see that cubes have their faces grouped together where possible.<br>
<img src="https://i.imgur.com/6AUB1yq.gif" alt="enter image description here"></p>
<h2 id="create-folder">Create Folder</h2>
<p>When the model is created the file will be placed into a new folder with the same name as the OBJ file. All material files will be placed into this folder as well.</p>
</div>
</body>

</html>