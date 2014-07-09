## Why to use Web UI with UE4?

There are few key ideas of using Web UI approach:

1. Web application development uses a **natural, designer-oriented workflow**, proved by thousands of developers.
2. It has very **fast iteration times** with live editing and testing independently from the game engine. No "game core" programming required while you're working on UI, and it's cool because you can work in parallel without "race conditions".
3. **Shorten time-to-market** because of time-tested pipeline and lots of existing tools, WYSIWYG editors, libraries, frameworks and templates.

Personally I find web UI perfect for lobby-like interfaces as hangar from World of Tanks.

## Difference between HUD and Scene UIs

one is local, second can be shared

HowTo
-----

> How to open *_local_* files with UIComponent?

You should set the link as *__vaquole://__Relative/Path/To/MyPage.html*, where the path is relative to your project dir (where .uproject file is situated).

> How to open *_https_* links?

/// OpenSSl for windows