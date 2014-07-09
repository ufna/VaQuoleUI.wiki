When UI component is enabled there are two performance-related things:

* UI component updates its texture each frame
* Memory copy occured each time internal renderer thread caches the web view frame

Depending on the total resolution of web views it can result with considerable FPS penalty.

To keep your framerate nice I recommend to follow this rules:

1. Use **[chuncked HUD](https://github.com/ufna/VaQuoleUI/wiki/HUD-component#chunk-system)** instead of one big view for the whole HUD. Not-chunked approach should be used for **full-screen menus only**.

1. Enable scene UI only when player is close enougth to interact with it or see it in details. **Disable it** in other case. While disabled it won't update the texture, but last view will be shown.

Second rule should be applied to HUD type menus when they're hidden too. Don't waste CPU time to cache things which are invisible to player.