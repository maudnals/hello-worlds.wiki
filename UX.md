![UX pyramid](https://s21.postimg.org/pk3lt6zsn/20161023_141020.jpg)

# Horizon/ground
* Black background: a false good idea
I wanted it to be immersive, but the black background turned out to be a bad idea.
![Black background: no grounding](https://raw.githubusercontent.com/wiki/maudnals/hello-worlds/img/PlainBlack-Screenshot.png)
Black background: no grounding
--> Fix: change black background to a gradient/deep one (although it makes no physical sense in space!). Guideline taken from https://uxdesign.cc/design-practices-in-virtual-reality-f900f5935826#.v0ci7seo3.
The img needs to be [equirectangular](https://en.wikipedia.org/wiki/Equirectangular_projection) (Check this [Flickr](https://www.flickr.com/groups/equirectangular/) collection)
![NightSky background](https://raw.githubusercontent.com/wiki/maudnals/hello-worlds/img/NightSky-Screenshot.png)
Too many disturbing lights -> need lower info density pic.

# Background - Neck angles - Position: a strong overlap

* If background has relief: 
To avoid perspective collisions I need to put the planets really high in the sky => neck angle too uncomfortable. 
![Mountain background: perspective collision](https://raw.githubusercontent.com/wiki/maudnals/hello-worlds/img/Mountains-Screenshot.png)
Mountain background: perspective collision.

--> Low horizon pic? No need!
Fix: play on camera position, mostly Y (but x also helps to avoid the mountain zone!)
Another upside is that it makes it less earth-looking, which is good: I'm on a sort of asteroid.

![Flat](https://raw.githubusercontent.com/wiki/maudnals/hello-worlds/img/Background-Flat.png)
![Spherical](https://raw.githubusercontent.com/wiki/maudnals/hello-worlds/img/Background-spherical.png)

Mountain background: Grounding + low-density information + No perspective collision + Neck comfort OK thanks to camera trick.
=> Grounding + low-density information must be inherent to your image, but for the rest a camera position/rotation change can do the trick. BTW low-density information can be attained by darkening the background.

# Comfortable angles

1st thing I noticed (thanks to trying in a real headset): Displaying planets in circles requires me to turn my head a lot.
--> Fix: Follow guidelines from https://medium.com/@hitsmachines/practical-vr-ce80427e8e9d#.tx03acsi7
=> 144* (77*2) without too much strain.



# Textures
![Textured planets](https://raw.githubusercontent.com/wiki/maudnals/hello-worlds/img/Textured.png)
Nice... but:
* Slow
* No easy transition
==> Use css colors instead

# Animations
* Had to use a texture, otherwise rotation on a sphere is invisible!
* No need for specific images for sphere textures: a basic rectangle is enough !
* Sources: 
** http://www.solarsystemscope.com/textures/
** https://textures.forrest.cz/textures/library/maps/Jupiter.jpg
* Simple rotation:
<video width="320" height="240" autoplay>
  <source src="img/simple-rotation.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>

[Simple planet rotation](https://youtu.be/_rmosxATFK0)

--> Feels a little off, don't you think? 
--> I wanted to add a smooth floating effect

# Contextual reticle
--> Fix: follow guidelines from https://uxdesign.cc/design-practices-in-virtual-reality-f900f5935826#.v0ci7seo3
Reticle animation:
~easeOutBack~ -> easeInOutQuint
http://easings.net/

# Info
https://www.washingtonpost.com/video/mars/public/ makes me realize that sound might be most suited

# Layout???
![User in the center and all planets around him](https://raw.githubusercontent.com/wiki/maudnals/hello-worlds/img/Layout-Circle.png)
--> Too much head turning!
=> Smooth rotation like in http://stampswebdesign.com/withersc/hud/index.html ?
--> Not good for spatial memory!
===> Idea: organise planets in clusters. 
That way, I can also more easily add other planets, and even talk about potential future homes! From design constraints was born a new idea... as always!