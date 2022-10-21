<body class="stackedit">1
  <div class="stackedit__html"><p><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki">Table of Contents</a></p>
<h1 id="converting-to-other-3d-formats">Converting To Other 3D Formats</h1>
<p>The <strong>.OBJ</strong> file format is the only 3D format that SpritePile 2.0 currently supports. Fortunately <strong>.OBJ</strong> is a very widely excepted file format and can be easily converted into other common formats such as <strong>.FBX</strong> and <strong>.DAE</strong>. In this short guide we will learn how to easily convert to other 3D file formats.</p>
<h2 id="export-your-project-to-obj">1) Export Your Project To OBJ</h2>
<p>This step is pretty self-explanatory but if you want additional information you can read more <a href="./ExportOBJ">here</a>.<br>
Be sure that you enable X-Mirroring!</p>
<p><img src="https://i.imgur.com/IZXXlA2.png" alt=""></p>
<h2 id="open-blender">2) Open Blender</h2>
<p>Blender is fantastic and free! You can download it from their website or from Steam. I would recommend just using whatever version is currently being distributed on Steam.</p>
<p><img src="https://i.imgur.com/W97TyMk.png" alt=""></p>
<h2 id="preparing-our-project">3) Preparing Our Project</h2>
<p>You can click pretty much anywhere (besides on buttons) and this little prompt in the center will disappear.</p>
<p><img src="https://i.imgur.com/UWbEid6.png" alt=""></p>
<h3 id="a-delete-everything-in-our-scene">3a) Delete Everything In Our Scene</h3>
<p>Right-Click “Collection” on the upper-right hand side of the window.</p>
<p><img src="https://i.imgur.com/HFx2bgl.png" alt=""></p>
<p>Now all you have to do is click “Delete Hierarchy”.</p>
<p><img src="https://i.imgur.com/BmsG74R.png" alt=""></p>
<h3 id="b-fix-the-color-management">3b) Fix the color management</h3>
<p>Find the <em>Color Management</em> options, set <em>Display Device</em> to <em>None</em> and <em>Sequencer</em> to <em>Raw</em>.<br>
This information is also available <a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki/ColorManagement">here</a>.</p>
<h2 id="import-our-obj-file">4) Import Our OBJ File</h2>
<p>You can find the import option by following <strong>File</strong> --&gt; <strong>Import</strong> --&gt; <strong>Wavefront (.OBJ)</strong></p>
<p><img src="https://i.imgur.com/YljGBpd.png" alt=""></p>
<p>If you want to avoid fixing the rotation (as shown in step 4a) set your import settings to match the ones shown here.<br>
<img src="https://i.imgur.com/XZh4Qj4.png" alt=""></p>
<p>Forward: Y Forward<br>
Up: Z Up</p>
<p>Now you just need to find your file and import it!</p>
<h2 id="a-fixing-rotation-issue">4a) Fixing Rotation Issue</h2>
<p>When you first import the OBJ model you’ll notice that it’s rotated. This is easy to fix!</p>
<p><img src="https://i.imgur.com/Cpd9b4N.png" alt=""></p>
<p>Just click on the model (in the 3D space) and then you’ll see on the right-hand side of the screen that you have some new options! Look for the rotation that is set to 90 and change it to 0.</p>
<p><img src="https://i.imgur.com/pbN6zPs.png" alt=""></p>
<p><img src="https://i.imgur.com/XDdxHjV.png" alt=""></p>
<p>If you’ve done it correctly then your model should now be rotated properly.</p>
<p><img src="https://i.imgur.com/iCF9dq8.png" alt=""></p>
<h2 id="export-to-your-desired-file-format">5) Export To Your Desired File Format</h2>
<p>Finally we just need to export our model to our desired file format. For <strong>.FBX</strong> you would go <strong>File</strong> --&gt; <strong>Export</strong> --&gt; <strong>FBX (.fbx)</strong>.</p>
<p><img src="https://i.imgur.com/6aMC2vE.png" alt=""></p>
<h2 id="final-thoughts">Final Thoughts</h2>
<p>This may seem like a large process to follow but it’s actually very easy and takes less than a minute. You’re also guaranteed an up-to-date file since Blender receives frequent updates.</p>
</div>
</body>

</html>