Currently the Unreal Engine 4 build system doesn't package third party DLLs, so you have to make some additional steps to add plugin dependencies and HTML5 content manually.

1. Check that [you've added](https://github.com/ufna/VaQuoleUI/wiki/Game-project-setup#add-to-dependencies) plugin to your project's dependencies list

1. Copy **Win32 Qt DLLs** from Binaries supplied with plugin release ([(you've put them](https://github.com/ufna/VaQuoleUI/wiki/Game-project-setup#install-binaries) to the engine's installation folder before). Use **exactly Win32** binaries!

1. Copy the **folder with your UI resources** (f.e. _UIResources_) to the top level folder of the game, next to the Binaries and Content folders.

If **https** connection is required for your web application, ensure that you've included [[OpenSSL redistutables|SSL-support]] with your game installer.