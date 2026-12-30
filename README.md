<p>
<a href="https://krupanjac.dev">
<picture>
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="images/hero-dark-still.jpg">
<source media="(prefers-reduced-motion: reduce)" srcset="images/hero-light-still.jpg">
<source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.webp">
<img src="images/hero-light.webp" width="100%" alt="Arsen Đurđev. Real-time rendering and engine programming. The name stands over a slow flight across violet mountains.">
</picture>
</a>
</p>

When I like something, I rebuild it to find out how it works. In 2018 that was Snake and Flappy Bird. Since then it has been Minecraft, Figma, Super Mario, a Markdown editor and a neural network.

I'm a software engineer from Serbia, and I study at the School of Electrical Engineering in Belgrade. Rendering is the part I like best: terrain, canvases, anything that has to be on screen within 16.7 ms. The mountains above come from a shader in my portfolio.

**[krupanjac.dev](https://krupanjac.dev)** · **[LinkedIn](https://linkedin.com/in/arsendjurdjev)**

## Wonder

For most of 2026 I worked on the canvas of [Wonder](https://wonder.design), an AI design tool. These are parts I worked on with the team, and you can try all of them:

<table>
<tr><td><b>Shaders</b></td><td>the engine that runs them, and the presets</td><td><a href="https://wonder.design/changelog/launch-week">April</a></td></tr>
<tr><td><b>Text</b></td><td>a custom caret, alignment lines, several styles in one layer</td><td><a href="https://wonder.design/changelog/launch-week">April</a>, <a href="https://wonder.design/changelog/grid-capture-and-mcp">September</a></td></tr>
<tr><td><b>Layout</b></td><td>gap and padding handles, block, inline and grid layouts</td><td><a href="https://wonder.design/changelog/launch-week">April</a>, <a href="https://wonder.design/changelog/grid-capture-and-mcp">September</a></td></tr>
<tr><td><b>Desktop</b></td><td>the app for Mac and Windows</td><td><a href="https://wonder.design/changelog/github-and-desktop">July</a></td></tr>
<tr><td><b>Gradients</b></td><td>edited right on the canvas</td><td><a href="https://wonder.design/changelog/gradients-and-presence">August</a></td></tr>
</table>

## What I'm building now

<a href="https://lambdax.krupanjac.dev"><img src="images/lambdax.jpg" width="100%" alt="LAMBDA X: an armed figure stands in the doorway of a dark living room. Your world is the battlefield."></a>

### [LAMBDA X](https://lambdax.krupanjac.dev)

A shooter that takes place where you are. Enemy soldiers stand on the real ground around you, take cover and shoot back, and you see them through your phone. I'm making all of it: the game in Unity, the servers in Go and the site in SvelteKit. It's coming soon, and the wishlist is open.

<br>

<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="images/arma-srbija-still.jpg">
<img src="images/arma-srbija.webp" width="100%" alt="The new Arma Srbija site. A recruitment poster prints itself onto paper, then a military service booklet opens and its pages turn.">
</picture>

### [Arma Srbija](https://armasrbija.rs)

The home of a Serbian Arma 3 community of more than 150 people: attendance, ranks, medals, missions and replays, all tied to Discord. I've looked after its bot since 2023, and I now build and run the whole platform alone.

This is the new design, which isn't live yet. A soldier's record used to be a paper booklet, so on the site it is one again. The home page is a recruitment poster that prints itself, and your profile has pages you can turn. (Соко, the soldier in the picture, is made up.)

<sub>Angular · TypeScript · Express · PostgreSQL · Python</sub>

## Things I rebuilt

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Krupanjac/minecraft-cpp"><img src="images/minecraft-cpp.jpg" alt="The word KRUPANJ built from giant blocks above a valley at night"></a>
<h3>Minecraft → <a href="https://github.com/Krupanjac/minecraft-cpp">minecraft-cpp</a></h3>
An endless world with volumetric light, my own rigid-body physics, a multiplayer server and optional ray tracing in a compute shader.
<br><br>
<sub>C++20 · OpenGL 4.5</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Krupanjac/wigma"><img src="images/wigma.jpg" alt="The wigma editor with a drawing of purple mountains and the sun selected"></a>
<h3>Figma → <a href="https://github.com/Krupanjac/wigma">wigma</a></h3>
A vector editor for several people at once, written in four days. The geometry is C compiled to WebAssembly, and a C++ server keeps everyone in sync.
<br><br>
<sub>Angular · PixiJS · Yjs · C · C++</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Krupanjac/super-dule-saves-tenerife"><img src="images/super-dule.jpg" alt="A bald Mario jumps in front of a pixel-art sunset over a bay"></a>
<h3>Super Mario → <a href="https://github.com/Krupanjac/super-dule-saves-tenerife">Super Dule Bros</a></h3>
Mario is bald, his name is Dule, and he has to save Tenerife. The characters were drawn in Wonder.
<br><br>
<sub>TypeScript · React</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Krupanjac/Markpad"><img src="images/markpad.jpg" alt="Markpad with Markdown on the left and the live preview on the right"></a>
<h3>A Markdown editor → <a href="https://github.com/Krupanjac/Markpad">Markpad</a></h3>
Live preview, a gap buffer for the text, and an interface that draws itself. It was my excuse to learn C3, a young systems language.
<br><br>
<sub>C3 · Raylib</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Krupanjac/family-feud"><img src="images/porodicni-duel.jpg" alt="A Serbian Family Feud board asking for a reason why someone is late for work"></a>
<h3>Family Feud → <a href="https://github.com/Krupanjac/family-feud">Породични дуел</a></h3>
Made for events at my faculty. The question on the board: name a reason someone is late for work.
<br><br>
<sub>Python · Pygame</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Krupanjac/xor-neural-network-in-c"><img src="images/xor.jpg" alt="A hand-drawn diagram of a neural network that computes XOR from OR, NAND and AND"></a>
<h3>A neural network → <a href="https://github.com/Krupanjac/xor-neural-network-in-c">XOR in plain C</a></h3>
No libraries, just enough neurons to learn XOR. It grew out of a <a href="https://github.com/Krupanjac/perceptron-in-c">single perceptron</a>.
<br><br>
<sub>C</sub>
</td>
</tr>
</table>

Still early: [counter-strike-cpp](https://github.com/Krupanjac/counter-strike-cpp), a new engine that so far has the original player movement, ported from the Half-Life SDK, and a map loader. And one thing I made because I needed it: [ai-usage](https://github.com/Krupanjac/ai-usage), a Mac menu bar app that shows how much of your Claude Code and Codex limits is left.

## The mountains

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Krupanjac/SFML-snake-game"><img src="images/snake-2018.jpg" alt="A snake made of flames crosses a backdrop of purple mountains"></a>
<br>
<sub><b>2018.</b> <a href="https://github.com/Krupanjac/SFML-snake-game">Snake</a>, made with Nikola Grujicic. The mountains are a picture.</sub>
</td>
<td width="50%" valign="top">
<img src="images/terrain-2026.jpg" alt="Violet mountains at dusk, rendered by a shader">
<br>
<sub><b>2026.</b> My portfolio's terrain shader. The mountains are math.</sub>
</td>
</tr>
</table>

Krupanj is a small town in the hills of western Serbia, and a *Krupanjac* is someone from there. That probably explains it.
