<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Welcome</title>
  <link rel="stylesheet" href="https://stackedit.io/style.css" />
</head>

<body class="stackedit">
  <div class="stackedit__html"><h1 id="spritepile-2.0">SpritePile 2.0</h1>
<p>This tool was designed with the intention of making sprite stack art easier to create. It provides many of the expected tools for drawing and a number of very useful export option.</p>
<p>Though it’s not the core focus of the tool, it can also be used to create 3D voxel art. You can export 3D models for use in Blender/Unity/Unreal engine.</p>
<h1 id="table-of-contents">Table of Contents</h1>
<h2 id="basic-functionality">Basic functionality</h2>
<ul>
<li><a href="./NewProjectSavingLoading.html"><strong>New project, saving, loading</strong></a></li>
</ul>
<h2 id="edit">Edit</h2>
<ul>
<li><a href="./UndoRedo.html"><strong>Undo/Redo</strong></a></li>
<li><a href="./ResizeCanvas.html"><strong>Resize Canvas</strong></a></li>
<li><a href="./Outline.html"><strong>Outline</strong></a></li>
</ul>
<h2 id="preview">Preview</h2>
<ul>
<li><a href="./View2D.html"><strong>2D View</strong></a></li>
<li><a href="./View3D.html"><strong>3D View</strong></a></li>
</ul>
<h2 id="drawing">Drawing</h2>
<ul>
<li><a href="./Pencil.html"><strong>Pencil</strong></a></li>
<li><a href="./Brush.html"><strong>Brush</strong></a></li>
<li><a href="./Eraser.html"><strong>Eraser</strong></a></li>
<li><a href="./Bucket2D.html"><strong>Bucket 2D</strong></a></li>
<li><a href="./Bucket3D.html"><strong>Bucket 3D</strong></a></li>
<li><a href="./Line.html"><strong>Line</strong></a></li>
<li><a href="./Rectangle.html"><strong>Rectangle</strong></a></li>
<li><a href="./Circle.html"><strong>Circle</strong></a></li>
<li><a href="./ColorReplace.html"><strong>Color Replace</strong></a></li>
<li><a href="./ColorPicker.html"><strong>Color Picker</strong></a></li>
</ul>
<h2 id="import">Import</h2>
<ul>
<li><a href="./ImportSlices.html"><strong>Slices</strong></a></li>
<li><a href="./ImportSprite.html"><strong>Sprite</strong></a></li>
</ul>
<h2 id="export">Export</h2>
<ul>
<li><a href="./ExportSlices.html"><strong>Slices</strong></a></li>
<li><a href="./ExportGif.html"><strong>GIF</strong></a></li>
<li><a href="./ExportOBJ.html"><strong>OBJ</strong></a></li>
</ul>
<h2 id="performance">Performance</h2>
<ul>
<li><a href="./PerformanceCanvasSize.html"><strong>Canvas Size</strong></a></li>
<li><a href="./PerformanceTools.html"><strong>Tools</strong></a></li>
<li><a href="./PerformanceTargetFramerate.html"><strong>Target Framerate</strong></a></li>
</ul>
<h2 id="steam-workshop">Steam Workshop</h2>
<ul>
<li><a href="./WorkshopBrowse.html"><strong>Browse</strong></a></li>
<li><a href="./WorkshopUpload.html"><strong>Upload</strong></a></li>
</ul>
<blockquote>
<p>Created by Sebastian Nigro, find me on <a href="https://twitter.com/Seabass_N">Twitter</a>!</p>
</blockquote>
<p>|<br>
|<br>
|<br>
|<br>
|<br>
|<br>
|<br>
|<br>
|<br>
|<br>
|<br>
|</p>
<h1 id="synchronization">Synchronization</h1>
<p>Synchronization is one of the biggest features of StackEdit. It enables you to synchronize any file in your workspace with other files stored in your <strong>Google Drive</strong>, your <strong>Dropbox</strong> and your <strong>GitHub</strong> accounts. This allows you to keep writing on other devices, collaborate with people you share the file with, integrate easily into your workflow… The synchronization mechanism takes place every minute in the background, downloading, merging, and uploading file modifications.</p>
<p>There are two types of synchronization and they can complement each other:</p>
<ul>
<li>
<p>The workspace synchronization will sync all your files, folders and settings automatically. This will allow you to fetch your workspace on any other device.</p>
<blockquote>
<p>To start syncing your workspace, just sign in with Google in the menu.</p>
</blockquote>
</li>
<li>
<p>The file synchronization will keep one file of the workspace synced with one or multiple files in <strong>Google Drive</strong>, <strong>Dropbox</strong> or <strong>GitHub</strong>.</p>
<blockquote>
<p>Before starting to sync files, you must link an account in the <strong>Synchronize</strong> sub-menu.</p>
</blockquote>
</li>
</ul>
<h2 id="open-a-file">Open a file</h2>
<p>You can open a file from <strong>Google Drive</strong>, <strong>Dropbox</strong> or <strong>GitHub</strong> by opening the <strong>Synchronize</strong> sub-menu and clicking <strong>Open from</strong>. Once opened in the workspace, any modification in the file will be automatically synced.</p>
<h2 id="save-a-file">Save a file</h2>
<p>You can save any file of the workspace to <strong>Google Drive</strong>, <strong>Dropbox</strong> or <strong>GitHub</strong> by opening the <strong>Synchronize</strong> sub-menu and clicking <strong>Save on</strong>. Even if a file in the workspace is already synced, you can save it to another location. StackEdit can sync one file with multiple locations and accounts.</p>
<h2 id="synchronize-a-file">Synchronize a file</h2>
<p>Once your file is linked to a synchronized location, StackEdit will periodically synchronize it by downloading/uploading any modification. A merge will be performed if necessary and conflicts will be resolved.</p>
<p>If you just have modified your file and you want to force syncing, click the <strong>Synchronize now</strong> button in the navigation bar.</p>
<blockquote>
<p><strong>Note:</strong> The <strong>Synchronize now</strong> button is disabled if you have no file to synchronize.</p>
</blockquote>
<h2 id="manage-file-synchronization">Manage file synchronization</h2>
<p>Since one file can be synced with multiple locations, you can list and manage synchronized locations by clicking <strong>File synchronization</strong> in the <strong>Synchronize</strong> sub-menu. This allows you to list and remove synchronized locations that are linked to your file.</p>
<h1 id="publication">Publication</h1>
<p>Publishing in StackEdit makes it simple for you to publish online your files. Once you’re happy with a file, you can publish it to different hosting platforms like <strong>Blogger</strong>, <strong>Dropbox</strong>, <strong>Gist</strong>, <strong>GitHub</strong>, <strong>Google Drive</strong>, <strong>WordPress</strong> and <strong>Zendesk</strong>. With <a href="http://handlebarsjs.com/">Handlebars templates</a>, you have full control over what you export.</p>
<blockquote>
<p>Before starting to publish, you must link an account in the <strong>Publish</strong> sub-menu.</p>
</blockquote>
<h2 id="publish-a-file">Publish a File</h2>
<p>You can publish your file by opening the <strong>Publish</strong> sub-menu and by clicking <strong>Publish to</strong>. For some locations, you can choose between the following formats:</p>
<ul>
<li>Markdown: publish the Markdown text on a website that can interpret it (<strong>GitHub</strong> for instance),</li>
<li>HTML: publish the file converted to HTML via a Handlebars template (on a blog for example).</li>
</ul>
<h2 id="update-a-publication">Update a publication</h2>
<p>After publishing, StackEdit keeps your file linked to that publication which makes it easy for you to re-publish it. Once you have modified your file and you want to update your publication, click on the <strong>Publish now</strong> button in the navigation bar.</p>
<blockquote>
<p><strong>Note:</strong> The <strong>Publish now</strong> button is disabled if your file has not been published yet.</p>
</blockquote>
<h2 id="manage-file-publication">Manage file publication</h2>
<p>Since one file can be published to multiple locations, you can list and manage publish locations by clicking <strong>File publication</strong> in the <strong>Publish</strong> sub-menu. This allows you to list and remove publication locations that are linked to your file.</p>
<h1 id="markdown-extensions">Markdown extensions</h1>
<p>StackEdit extends the standard Markdown syntax by adding extra <strong>Markdown extensions</strong>, providing you with some nice features.</p>
<blockquote>
<p><strong>ProTip:</strong> You can disable any <strong>Markdown extension</strong> in the <strong>File properties</strong> dialog.</p>
</blockquote>
<h2 id="smartypants">SmartyPants</h2>
<p>SmartyPants converts ASCII punctuation characters into “smart” typographic punctuation HTML entities. For example:</p>

<table>
<thead>
<tr>
<th></th>
<th>ASCII</th>
<th>HTML</th>
</tr>
</thead>
<tbody>
<tr>
<td>Single backticks</td>
<td><code>'Isn't this fun?'</code></td>
<td>‘Isn’t this fun?’</td>
</tr>
<tr>
<td>Quotes</td>
<td><code>"Isn't this fun?"</code></td>
<td>“Isn’t this fun?”</td>
</tr>
<tr>
<td>Dashes</td>
<td><code>-- is en-dash, --- is em-dash</code></td>
<td>– is en-dash, — is em-dash</td>
</tr>
</tbody>
</table><h2 id="katex">KaTeX</h2>
<p>You can render LaTeX mathematical expressions using <a href="https://khan.github.io/KaTeX/">KaTeX</a>:</p>
<p>The <em>Gamma function</em> satisfying <span class="katex--inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">Γ</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo stretchy="false">!</mo><mspace width="1em"></mspace><mi mathvariant="normal">∀</mi><mi>n</mi><mo>∈</mo><mi mathvariant="double-struck">N</mi></mrow><annotation encoding="application/x-tex">\Gamma(n) = (n-1)!\quad\forall n\in\mathbb N</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 1em; vertical-align: -0.25em;"></span><span class="mord">Γ</span><span class="mopen">(</span><span class="mord mathnormal">n</span><span class="mclose">)</span><span class="mspace" style="margin-right: 0.277778em;"></span><span class="mrel">=</span><span class="mspace" style="margin-right: 0.277778em;"></span></span><span class="base"><span class="strut" style="height: 1em; vertical-align: -0.25em;"></span><span class="mopen">(</span><span class="mord mathnormal">n</span><span class="mspace" style="margin-right: 0.222222em;"></span><span class="mbin">−</span><span class="mspace" style="margin-right: 0.222222em;"></span></span><span class="base"><span class="strut" style="height: 1em; vertical-align: -0.25em;"></span><span class="mord">1</span><span class="mclose">)!</span><span class="mspace" style="margin-right: 1em;"></span><span class="mord">∀</span><span class="mord mathnormal">n</span><span class="mspace" style="margin-right: 0.277778em;"></span><span class="mrel">∈</span><span class="mspace" style="margin-right: 0.277778em;"></span></span><span class="base"><span class="strut" style="height: 0.68889em; vertical-align: 0em;"></span><span class="mord mathbb">N</span></span></span></span></span> is via the Euler integral</p>
<p><span class="katex--display"><span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">Γ</mi><mo stretchy="false">(</mo><mi>z</mi><mo stretchy="false">)</mo><mo>=</mo><msubsup><mo>∫</mo><mn>0</mn><mi mathvariant="normal">∞</mi></msubsup><msup><mi>t</mi><mrow><mi>z</mi><mo>−</mo><mn>1</mn></mrow></msup><msup><mi>e</mi><mrow><mo>−</mo><mi>t</mi></mrow></msup><mi>d</mi><mi>t</mi> <mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">
\Gamma(z) = \int_0^\infty t^{z-1}e^{-t}dt\,.
</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 1em; vertical-align: -0.25em;"></span><span class="mord">Γ</span><span class="mopen">(</span><span style="margin-right: 0.04398em;" class="mord mathnormal">z</span><span class="mclose">)</span><span class="mspace" style="margin-right: 0.277778em;"></span><span class="mrel">=</span><span class="mspace" style="margin-right: 0.277778em;"></span></span><span class="base"><span class="strut" style="height: 2.32624em; vertical-align: -0.91195em;"></span><span class="mop"><span style="margin-right: 0.44445em; position: relative; top: -0.001125em;" class="mop op-symbol large-op">∫</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist" style="height: 1.41429em;"><span class="" style="top: -1.78805em; margin-left: -0.44445em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">0</span></span></span><span class="" style="top: -3.8129em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">∞</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist" style="height: 0.91195em;"><span class=""></span></span></span></span></span></span><span class="mspace" style="margin-right: 0.166667em;"></span><span class="mord"><span class="mord mathnormal">t</span><span class="msupsub"><span class="vlist-t"><span class="vlist-r"><span class="vlist" style="height: 0.864108em;"><span class="" style="top: -3.113em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span style="margin-right: 0.04398em;" class="mord mathnormal mtight">z</span><span class="mbin mtight">−</span><span class="mord mtight">1</span></span></span></span></span></span></span></span></span><span class="mord"><span class="mord mathnormal">e</span><span class="msupsub"><span class="vlist-t"><span class="vlist-r"><span class="vlist" style="height: 0.843556em;"><span class="" style="top: -3.113em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mtight">−</span><span class="mord mathnormal mtight">t</span></span></span></span></span></span></span></span></span><span class="mord mathnormal">d</span><span class="mord mathnormal">t</span><span class="mspace" style="margin-right: 0.166667em;"></span><span class="mord">.</span></span></span></span></span></span></p>
<blockquote>
<p>You can find more information about <strong>LaTeX</strong> mathematical expressions <a href="http://meta.math.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference">here</a>.</p>
</blockquote>
<h2 id="uml-diagrams">UML diagrams</h2>
<p>You can render UML diagrams using <a href="https://mermaidjs.github.io/">Mermaid</a>. For example, this will produce a sequence diagram:</p>
<pre class=" language-mermaid"><svg id="mermaid-svg-u2g0DBkpjiFC0XKz" width="100%" xmlns="http://www.w3.org/2000/svg" height="555" style="max-width: 814px;" viewBox="-50 -10 814 555"><style>#mermaid-svg-u2g0DBkpjiFC0XKz{font-family:"trebuchet ms",verdana,arial,sans-serif;font-size:16px;fill:#000000;}#mermaid-svg-u2g0DBkpjiFC0XKz .error-icon{fill:#552222;}#mermaid-svg-u2g0DBkpjiFC0XKz .error-text{fill:#552222;stroke:#552222;}#mermaid-svg-u2g0DBkpjiFC0XKz .edge-thickness-normal{stroke-width:2px;}#mermaid-svg-u2g0DBkpjiFC0XKz .edge-thickness-thick{stroke-width:3.5px;}#mermaid-svg-u2g0DBkpjiFC0XKz .edge-pattern-solid{stroke-dasharray:0;}#mermaid-svg-u2g0DBkpjiFC0XKz .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-svg-u2g0DBkpjiFC0XKz .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-svg-u2g0DBkpjiFC0XKz .marker{fill:#666;stroke:#666;}#mermaid-svg-u2g0DBkpjiFC0XKz .marker.cross{stroke:#666;}#mermaid-svg-u2g0DBkpjiFC0XKz svg{font-family:"trebuchet ms",verdana,arial,sans-serif;font-size:16px;}#mermaid-svg-u2g0DBkpjiFC0XKz .actor{stroke:hsl(0,0%,83%);fill:#eee;}#mermaid-svg-u2g0DBkpjiFC0XKz text.actor > tspan{fill:#333;stroke:none;}#mermaid-svg-u2g0DBkpjiFC0XKz .actor-line{stroke:#666;}#mermaid-svg-u2g0DBkpjiFC0XKz .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:#333;}#mermaid-svg-u2g0DBkpjiFC0XKz .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:#333;}#mermaid-svg-u2g0DBkpjiFC0XKz #arrowhead path{fill:#333;stroke:#333;}#mermaid-svg-u2g0DBkpjiFC0XKz .sequenceNumber{fill:white;}#mermaid-svg-u2g0DBkpjiFC0XKz #sequencenumber{fill:#333;}#mermaid-svg-u2g0DBkpjiFC0XKz #crosshead path{fill:#333;stroke:#333;}#mermaid-svg-u2g0DBkpjiFC0XKz .messageText{fill:#333;stroke:#333;}#mermaid-svg-u2g0DBkpjiFC0XKz .labelBox{stroke:hsl(0,0%,83%);fill:#eee;}#mermaid-svg-u2g0DBkpjiFC0XKz .labelText,#mermaid-svg-u2g0DBkpjiFC0XKz .labelText > tspan{fill:#333;stroke:none;}#mermaid-svg-u2g0DBkpjiFC0XKz .loopText,#mermaid-svg-u2g0DBkpjiFC0XKz .loopText > tspan{fill:#333;stroke:none;}#mermaid-svg-u2g0DBkpjiFC0XKz .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:hsl(0,0%,83%);fill:hsl(0,0%,83%);}#mermaid-svg-u2g0DBkpjiFC0XKz .note{stroke:hsl(60,100%,23.3333333333%);fill:#ffa;}#mermaid-svg-u2g0DBkpjiFC0XKz .noteText,#mermaid-svg-u2g0DBkpjiFC0XKz .noteText > tspan{fill:#333;stroke:none;}#mermaid-svg-u2g0DBkpjiFC0XKz .activation0{fill:#f4f4f4;stroke:#666;}#mermaid-svg-u2g0DBkpjiFC0XKz .activation1{fill:#f4f4f4;stroke:#666;}#mermaid-svg-u2g0DBkpjiFC0XKz .activation2{fill:#f4f4f4;stroke:#666;}#mermaid-svg-u2g0DBkpjiFC0XKz:root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}#mermaid-svg-u2g0DBkpjiFC0XKz sequence{fill:apa;}</style><g></g><g><line id="actor84" x1="75" y1="5" x2="75" y2="544" class="actor-line" stroke-width="0.5px" stroke="#999"></line><rect x="0" y="0" fill="#eaeaea" stroke="#666" width="150" height="65" rx="3" ry="3" class="actor"></rect><text x="75" y="32.5" style="text-anchor: middle; font-weight: 400; font-family: &quot;Open-Sans&quot;, &quot;sans-serif&quot;;" dominant-baseline="central" alignment-baseline="central" class="actor"><tspan x="75" dy="0">Alice</tspan></text></g><g><line id="actor85" x1="318" y1="5" x2="318" y2="544" class="actor-line" stroke-width="0.5px" stroke="#999"></line><rect x="243" y="0" fill="#eaeaea" stroke="#666" width="150" height="65" rx="3" ry="3" class="actor"></rect><text x="318" y="32.5" style="text-anchor: middle; font-weight: 400; font-family: &quot;Open-Sans&quot;, &quot;sans-serif&quot;;" dominant-baseline="central" alignment-baseline="central" class="actor"><tspan x="318" dy="0">Bob</tspan></text></g><g><line id="actor86" x1="539" y1="5" x2="539" y2="544" class="actor-line" stroke-width="0.5px" stroke="#999"></line><rect x="464" y="0" fill="#eaeaea" stroke="#666" width="150" height="65" rx="3" ry="3" class="actor"></rect><text x="539" y="32.5" style="text-anchor: middle; font-weight: 400; font-family: &quot;Open-Sans&quot;, &quot;sans-serif&quot;;" dominant-baseline="central" alignment-baseline="central" class="actor"><tspan x="539" dy="0">John</tspan></text></g><defs><marker id="arrowhead" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="12" markerHeight="12" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z"></path></marker></defs><defs><marker id="crosshead" markerWidth="15" markerHeight="8" orient="auto" refX="16" refY="4"><path fill="black" stroke="#000000" style="stroke-dasharray: 0px, 0px;" stroke-width="1px" d="M 9,2 V 6 L16,4 Z"></path><path fill="none" stroke="#000000" style="stroke-dasharray: 0px, 0px;" stroke-width="1px" d="M 0,1 L 6,7 M 6,1 L 0,7"></path></marker></defs><defs><marker id="filled-head" refX="18" refY="7" markerWidth="20" markerHeight="28" orient="auto"><path d="M 18,7 L9,13 L14,7 L9,1 Z"></path></marker></defs><defs><marker id="sequencenumber" refX="15" refY="15" markerWidth="60" markerHeight="40" orient="auto"><circle cx="15" cy="15" r="6"></circle></marker></defs><text x="197" y="80" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="messageText" dy="1em">Hello Bob, how are you?</text><line x1="75" y1="113" x2="318" y2="113" class="messageLine0" stroke-width="2" stroke="none" style="fill: none;" marker-end="url(#arrowhead)"></line><text x="429" y="128" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="messageText" dy="1em">How about you John?</text><line x1="318" y1="161" x2="539" y2="161" style="stroke-dasharray: 3px, 3px; fill: none;" class="messageLine1" stroke-width="2" stroke="none" marker-end="url(#arrowhead)"></line><text x="197" y="176" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="messageText" dy="1em">I am good thanks!</text><line x1="318" y1="209" x2="75" y2="209" style="stroke-dasharray: 3px, 3px; fill: none;" class="messageLine1" stroke-width="2" stroke="none" marker-end="url(#crosshead)"></line><text x="429" y="224" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="messageText" dy="1em">I am good thanks!</text><line x1="318" y1="257" x2="539" y2="257" class="messageLine0" stroke-width="2" stroke="none" style="fill: none;" marker-end="url(#crosshead)"></line><g><rect x="564" y="267" fill="#EDF2AE" stroke="#666" width="150" height="96" rx="0" ry="0" class="note"></rect><text x="639" y="272" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="noteText" dy="1em"><tspan x="639">Bob thinks a long</tspan></text><text x="639" y="291" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="noteText" dy="1em"><tspan x="639">long time, so long</tspan></text><text x="639" y="310" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="noteText" dy="1em"><tspan x="639">that the text does</tspan></text><text x="639" y="329" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="noteText" dy="1em"><tspan x="639">not fit on a row.</tspan></text></g><text x="197" y="378" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="messageText" dy="1em">Checking with John...</text><line x1="318" y1="411" x2="75" y2="411" style="stroke-dasharray: 3px, 3px; fill: none;" class="messageLine1" stroke-width="2" stroke="none"></line><text x="307" y="426" text-anchor="middle" dominant-baseline="middle" alignment-baseline="middle" style="font-family: &quot;trebuchet ms&quot;, verdana, arial, sans-serif; font-weight: 400;" class="messageText" dy="1em">Yes... John, how are you?</text><line x1="75" y1="459" x2="539" y2="459" class="messageLine0" stroke-width="2" stroke="none" style="fill: none;"></line><g><rect x="0" y="479" fill="#eaeaea" stroke="#666" width="150" height="65" rx="3" ry="3" class="actor"></rect><text x="75" y="511.5" style="text-anchor: middle; font-weight: 400; font-family: &quot;Open-Sans&quot;, &quot;sans-serif&quot;;" dominant-baseline="central" alignment-baseline="central" class="actor"><tspan x="75" dy="0">Alice</tspan></text></g><g><rect x="243" y="479" fill="#eaeaea" stroke="#666" width="150" height="65" rx="3" ry="3" class="actor"></rect><text x="318" y="511.5" style="text-anchor: middle; font-weight: 400; font-family: &quot;Open-Sans&quot;, &quot;sans-serif&quot;;" dominant-baseline="central" alignment-baseline="central" class="actor"><tspan x="318" dy="0">Bob</tspan></text></g><g><rect x="464" y="479" fill="#eaeaea" stroke="#666" width="150" height="65" rx="3" ry="3" class="actor"></rect><text x="539" y="511.5" style="text-anchor: middle; font-weight: 400; font-family: &quot;Open-Sans&quot;, &quot;sans-serif&quot;;" dominant-baseline="central" alignment-baseline="central" class="actor"><tspan x="539" dy="0">John</tspan></text></g></svg></pre>
<p>And this will produce a flow chart:</p>
<pre class=" language-mermaid"><svg id="mermaid-svg-FvZZykIeLX1v92cZ" width="100%" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" height="174.43331909179688" style="max-width: 502.82000732421875px;" viewBox="0 0 502.82000732421875 174.43331909179688"><style>#mermaid-svg-FvZZykIeLX1v92cZ{font-family:"trebuchet ms",verdana,arial,sans-serif;font-size:16px;fill:#000000;}#mermaid-svg-FvZZykIeLX1v92cZ .error-icon{fill:#552222;}#mermaid-svg-FvZZykIeLX1v92cZ .error-text{fill:#552222;stroke:#552222;}#mermaid-svg-FvZZykIeLX1v92cZ .edge-thickness-normal{stroke-width:2px;}#mermaid-svg-FvZZykIeLX1v92cZ .edge-thickness-thick{stroke-width:3.5px;}#mermaid-svg-FvZZykIeLX1v92cZ .edge-pattern-solid{stroke-dasharray:0;}#mermaid-svg-FvZZykIeLX1v92cZ .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-svg-FvZZykIeLX1v92cZ .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-svg-FvZZykIeLX1v92cZ .marker{fill:#666;stroke:#666;}#mermaid-svg-FvZZykIeLX1v92cZ .marker.cross{stroke:#666;}#mermaid-svg-FvZZykIeLX1v92cZ svg{font-family:"trebuchet ms",verdana,arial,sans-serif;font-size:16px;}#mermaid-svg-FvZZykIeLX1v92cZ .label{font-family:"trebuchet ms",verdana,arial,sans-serif;color:#000000;}#mermaid-svg-FvZZykIeLX1v92cZ .cluster-label text{fill:#333;}#mermaid-svg-FvZZykIeLX1v92cZ .cluster-label span{color:#333;}#mermaid-svg-FvZZykIeLX1v92cZ .label text,#mermaid-svg-FvZZykIeLX1v92cZ span{fill:#000000;color:#000000;}#mermaid-svg-FvZZykIeLX1v92cZ .node rect,#mermaid-svg-FvZZykIeLX1v92cZ .node circle,#mermaid-svg-FvZZykIeLX1v92cZ .node ellipse,#mermaid-svg-FvZZykIeLX1v92cZ .node polygon,#mermaid-svg-FvZZykIeLX1v92cZ .node path{fill:#eee;stroke:#999;stroke-width:1px;}#mermaid-svg-FvZZykIeLX1v92cZ .node .label{text-align:center;}#mermaid-svg-FvZZykIeLX1v92cZ .node.clickable{cursor:pointer;}#mermaid-svg-FvZZykIeLX1v92cZ .arrowheadPath{fill:#333333;}#mermaid-svg-FvZZykIeLX1v92cZ .edgePath .path{stroke:#666;stroke-width:1.5px;}#mermaid-svg-FvZZykIeLX1v92cZ .flowchart-link{stroke:#666;fill:none;}#mermaid-svg-FvZZykIeLX1v92cZ .edgeLabel{background-color:white;text-align:center;}#mermaid-svg-FvZZykIeLX1v92cZ .edgeLabel rect{opacity:0.5;background-color:white;fill:white;}#mermaid-svg-FvZZykIeLX1v92cZ .cluster rect{fill:hsl(210,66.6666666667%,95%);stroke:#26a;stroke-width:1px;}#mermaid-svg-FvZZykIeLX1v92cZ .cluster text{fill:#333;}#mermaid-svg-FvZZykIeLX1v92cZ .cluster span{color:#333;}#mermaid-svg-FvZZykIeLX1v92cZ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:"trebuchet ms",verdana,arial,sans-serif;font-size:12px;background:hsl(-160,0%,93.3333333333%);border:1px solid #26a;border-radius:2px;pointer-events:none;z-index:100;}#mermaid-svg-FvZZykIeLX1v92cZ:root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}#mermaid-svg-FvZZykIeLX1v92cZ flowchart{fill:apa;}</style><g><g class="output"><g class="clusters"></g><g class="edgePaths"><g class="edgePath LS-A LE-B" style="opacity: 1;" id="L-A-B"><path class="path" d="M109.67378624267701,67.60832977294922L170.0749969482422,38.85832977294922L246.16666412353516,38.85832977294922" marker-end="url(https://stackedit.io/app#arrowhead109)" style="fill:none"></path><defs><marker id="arrowhead109" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="strokeWidth" markerWidth="8" markerHeight="6" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" class="arrowheadPath" style="stroke-width: 1px; stroke-dasharray: 1px, 0px;"></path></marker></defs></g><g class="edgePath LS-A LE-C" style="opacity: 1;" id="L-A-C"><path class="path" d="M109.67378624267701,114.32498931884766L170.0749969482422,143.07498931884766L226.9499969482422,143.07498931884766" marker-end="url(https://stackedit.io/app#arrowhead110)" style="fill:none"></path><defs><marker id="arrowhead110" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="strokeWidth" markerWidth="8" markerHeight="6" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" class="arrowheadPath" style="stroke-width: 1px; stroke-dasharray: 1px, 0px;"></path></marker></defs></g><g class="edgePath LS-B LE-D" style="opacity: 1;" id="L-B-D"><path class="path" d="M307.8833236694336,38.85832977294922L352.09999084472656,38.85832977294922L400.1574218001457,68.90923011635829" marker-end="url(https://stackedit.io/app#arrowhead111)" style="fill:none"></path><defs><marker id="arrowhead111" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="strokeWidth" markerWidth="8" markerHeight="6" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" class="arrowheadPath" style="stroke-width: 1px; stroke-dasharray: 1px, 0px;"></path></marker></defs></g><g class="edgePath LS-C LE-D" style="opacity: 1;" id="L-C-D"><path class="path" d="M327.09999084472656,143.07498931884766L352.09999084472656,143.07498931884766L400.1574199179397,114.02409014499051" marker-end="url(https://stackedit.io/app#arrowhead112)" style="fill:none"></path><defs><marker id="arrowhead112" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="strokeWidth" markerWidth="8" markerHeight="6" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" class="arrowheadPath" style="stroke-width: 1px; stroke-dasharray: 1px, 0px;"></path></marker></defs></g></g><g class="edgeLabels"><g class="edgeLabel" style="opacity: 1;" transform="translate(170.0749969482422,38.85832977294922)"><g transform="translate(-31.875,-13.358329772949219)" class="label"><rect rx="0" ry="0" width="63.75" height="26.716659545898438"></rect><foreignObject width="63.75" height="26.716659545898438"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;"><span id="L-L-A-B" class="edgeLabel L-LS-A' L-LE-B">Link text</span></div></foreignObject></g></g><g class="edgeLabel" style="opacity: 1;" transform=""><g transform="translate(0,0)" class="label"><rect rx="0" ry="0" width="0" height="0"></rect><foreignObject width="0" height="0"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;"><span id="L-L-A-C" class="edgeLabel L-LS-A' L-LE-C"></span></div></foreignObject></g></g><g class="edgeLabel" style="opacity: 1;" transform=""><g transform="translate(0,0)" class="label"><rect rx="0" ry="0" width="0" height="0"></rect><foreignObject width="0" height="0"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;"><span id="L-L-B-D" class="edgeLabel L-LS-B' L-LE-D"></span></div></foreignObject></g></g><g class="edgeLabel" style="opacity: 1;" transform=""><g transform="translate(0,0)" class="label"><rect rx="0" ry="0" width="0" height="0"></rect><foreignObject width="0" height="0"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;"><span id="L-L-C-D" class="edgeLabel L-LS-C' L-LE-D"></span></div></foreignObject></g></g></g><g class="nodes"><g class="node default" style="opacity: 1;" id="flowchart-A-440" transform="translate(60.599998474121094,90.96665954589844)"><rect rx="0" ry="0" x="-52.599998474121094" y="-23.35832977294922" width="105.19999694824219" height="46.71665954589844" class="label-container"></rect><g class="label" transform="translate(0,0)"><g transform="translate(-42.599998474121094,-13.358329772949219)"><foreignObject width="85.19999694824219" height="26.716659545898438"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">Square Rect</div></foreignObject></g></g></g><g class="node default" style="opacity: 1;" id="flowchart-B-441" transform="translate(277.0249938964844,38.85832977294922)"><circle x="-30.85832977294922" y="-23.35832977294922" r="30.85832977294922" class="label-container"></circle><g class="label" transform="translate(0,0)"><g transform="translate(-20.85832977294922,-13.358329772949219)"><foreignObject width="41.71665954589844" height="26.716659545898438"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">Circle</div></foreignObject></g></g></g><g class="node default" style="opacity: 1;" id="flowchart-C-443" transform="translate(277.0249938964844,143.07498931884766)"><rect rx="5" ry="5" x="-50.07499694824219" y="-23.35832977294922" width="100.14999389648438" height="46.71665954589844" class="label-container"></rect><g class="label" transform="translate(0,0)"><g transform="translate(-40.07499694824219,-13.358329772949219)"><foreignObject width="80.14999389648438" height="26.716659545898438"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">Round Rect</div></foreignObject></g></g></g><g class="node default" style="opacity: 1;" id="flowchart-D-445" transform="translate(435.9599838256836,90.96665954589844)"><polygon points="58.85999450683594,0 117.71998901367188,-58.85999450683594 58.85999450683594,-117.71998901367188 0,-58.85999450683594" transform="translate(-58.85999450683594,58.85999450683594)" class="label-container"></polygon><g class="label" transform="translate(0,0)"><g transform="translate(-32.041664123535156,-13.358329772949219)"><foreignObject width="64.08332824707031" height="26.716659545898438"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">Rhombus</div></foreignObject></g></g></g></g></g></g></svg></pre>
</div>
</body>

</html>
