_All images can be opened with the orinal size by RMB -> "Open image in new tab"_

## Overview

HUD component is designed for **on-screen content** output, like classic HUD elements (status bar, chat, skills, health, etc.) or fullscreen menus (main menu, hangar, lobby, etc.).\

To add the component to the blueprint select `Va Quole HUD` in the components list. _I recommend to manage components of this type with your HUD blueprint._

Being initialized HUD component is automatically registered to receive player input. If input is enabled for the component, it will automatically grab the mouse position.

Check [[JavaScript API|JavaScript-API]] article to know how to interact with HUD, update values and get feedback.


## Chunk system

In most cases you should handle HUD elements separately because of [[performance considerations|Performance-considerations]]. For HUD component you must set its XY screen position (it's necessary to grab the mouse position properly), small texture size of enough resolution, and then draw the chunk on its position.

![](http://i.gyazo.com/597c4ab8c4c1e216219fd35ab8a68af0.png)
![](http://ufna.ru/github/vaquoleui/vaquoleui_chunk-hud.jpg)


## Fullscreen HUD

It's really easy to draw full-screen HUD, which is suitable for main menu or lobby screen. See the example below.

![](http://ufna.ru/github/vaquoleui/vaquoleui_fullscreen-hud.jpg)
