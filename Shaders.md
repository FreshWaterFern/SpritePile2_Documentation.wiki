<body class="stackedit">1
  <div class="stackedit__html"><p><a href="https://github.com/Seabass-PE/SpritePile2_Documentation/wiki">Table of Contents</a></p>
<h1 id="performance---shaders">Performance - Shaders</h1>
<h2 id="d-shaders">3D Shaders</h2>
<p>This feature allows you to view your sprite stack model in 3D space with SSAO and shadow maps. Drawing these shaders is particularly GPU dependent so a low-end computer would benefit from disabled this.</p>
<p><strong>Shaders (Enabled)</strong><br>
<img src="https://i.imgur.com/lcZSNjA.png" alt=""></p>
<p><strong>Shaders (Disabled)</strong><br>
<img src="https://i.imgur.com/2i3Ub8w.png" alt=""></p>
<h2 id="shadow-map-size">Shadow Map Size</h2>
<p>This is the size of the shadow map texture. A larger value will provide sharper shadows at the cost of a bit of extra processing and memory. Fortunately shadows are only updated when you first open the 3D preview. The value you set for this has to be divisible by 256 and can be any value from 256 to 8192.</p>
<p><strong>Here’s what a shadow map size of 512 looks like</strong><br>
<img src="https://i.imgur.com/DU4VYzM.png" alt=""></p>
<h2 id="bloom">Bloom</h2>
<p>Bloom brightens and softens a scene. This can be specifically enabled/disabled for both 2D/3D previews.</p>
<p><strong>Here’s the same scene with bloom</strong><br>
<img src="https://i.imgur.com/V40ntZE.png" alt=""></p>
<h2 id="anti-aliasing">Anti-Aliasing</h2>
<p>Commonly known as “AA” this will soften the edges of pixelated corners. It’s hardly noticeable unless you are looking for it but this is another one of those <em>nice to have</em> features.</p>
<p><strong>This is the same as above except with AA disabled</strong><br>
<img src="https://i.imgur.com/n89CnBR.png" alt=""></p>
</div>
</body>

</html>
