# Blender Integration
Armory is directly integrated into Blender as an add-on, so there is no need to leave your favorite 3D software to create awesome games. You can use the workflows you are used to without having to constantly switch between different programs.

![Armory screenshot](https://cdn.discordapp.com/attachments/983073364144963654/983423470429958174/ArmoryInterface.png)

# Render Path
Armory's render path is designed to work with Blender's material nodes. You can create beautiful materials with ease and choose from a broad range of post-processing effects. Projects can configure multiple render paths so that the optimal one can be selected for the target plaform and hardware. If you need more fine-grained control, you can code your own shaders and even create your own render path from scratch!

![Comparison of screen space reflection parameters](https://github.com/armory3d/armory_wiki_images/raw/master/graphics/se/SSRSearch.gif)

![Celshader driver example](https://github.com/armory3d/driver_celshade_example/raw/master/pic.jpg "Celshader driver example")

Learn more: [Materials](https://github.com/armory3d/armory/wiki/materials) | [Post-Processing](https://github.com/armory3d/armory/wiki/screen-effects)

# Scripting
For creating the interactive behaviour of your game, you can decide between writing [Haxe](https://haxe.org/) code or using visual scripting in the form of logic nodes. Logic nodes are easy to learn and provide you with a great variety of functionality. Creating your own logic nodes to encapsulate specific functionality is very straightforward.

![Logic node editor](https://github.com/armory3d/armory_wiki_images/raw/master/getting_started/tanks/9.jpg)

[Learn more](https://github.com/armory3d/armory/wiki/Introduction-to-Logic-Nodes)

# UI
Armory comes with its own UI library and a corresponding WYSIWYG editor, making it easy to add user interfaces to your game.

![Armory2D editor](https://github.com/armory3d/armory2d/raw/master/img.jpg)

[Learn more](https://github.com/armory3d/armory2d)

# Cross-Platform Support
Thanks to the underlying [Kha](http://kha.tech/) framework, Armory runs almost everywhere! Whether you want to target desktop computers, browsers, mobile phones or consoles, Armory can export your game to those platforms. By the way, you can try out the Armory examples and templates directly in your browser: [Armory Examples Browser](https://armory3d.github.io/armory_examples_browser/).

![Armory exporter panel](https://github.com/armory3d/armory_wiki_images/raw/master/getting_started/playground/13.jpg)

# Physics
Armory makes use of the Bullet physics engine to simulate all kinds of dynamic movements. It can also be configured to use the Oimo physics engine instead.

Notable features:
- Rigid body simulation
- Soft body simulation
- Ragdoll simulation
- Ray casting
- Collision groups
- Simulation of breaking/fractured meshes

[Learn more](https://github.com/armory3d/armory/wiki/physics)

# Navigation
Add believable NPC behaviour to your game by letting actors move on navigation meshes. Armory uses the Recast navigation system but can be configured to use any other navigation engine.

[Learn more](https://github.com/armory3d/armory/wiki/navmesh)

# Particles
Armory supports both emitter and hair particle systems that can be used to create stunning visual effects or grassy landscapes for example. Internally, GPU instancing is used to achieve the best possible performance.

# Animation
- Keyframes
- Armatures using GPU skinning (is that true?)
- Shape Keys
- Tilesheets

# Lighting
- Light Mapping
- Area Lights using Linearly Transformed Cosines (LTC)
- Reflection Probes
- IES textures

![IES lights](https://cdn.discordapp.com/attachments/983073364144963654/983423470882939030/ArmoryIESLights.png)

# Free and Open Source
Armory is completely free and its source code is available on [GitHub](https://github.com/armory3d/armory). You need to change something specific to your game in the engine? It couldn't be more easy. You don't know how exactly something works and the documentation is unclear? You can easily look it up! Armory uses a [permissive license](https://github.com/armory3d/armory/blob/master/LICENSE.md) and compared to another well-known Blender game engine your games aren't restricted by the GNU GPL license.