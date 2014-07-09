_All images can be opened with the orinal size by RMB -> "Open image in new tab"_

## Overview

Scene UI component is designed to be placed on scene as it was done in Doom 3. For example, you can use it to create ingame computer terminal, TV or even magical door look - it's the best place to use Scene UI.

To add the component to the blueprint select `Va Quole Scene UI` in the components list.

Check [[JavaScript API|JavaScript-API]] article to know how to interact with Scene UI component to setup any gameplay events you want.


## Surface mapping

VaQuoleUI supports not only flat surfaces - you can use any curved surface that uses **Planar** or **Cylindrical** mapping. To handle mouse input properly set the corresponding value for `SurfaceMapping` variable in Scene UI component defaults.

![](http://ufna.ru/github/vaquoleui/vaquoleui_curved.jpg)

Mesh axes align is very important! X **must** be a forward vector:

![](http://ufna.ru/github/vaquoleui/vaquoleui_curved_vectors.jpg)


## Limitations

* Function `ActorHasWebUI()` returns only first StaticMesh component found in target actor. Multiple meshes or skeletal meshes are not supported.