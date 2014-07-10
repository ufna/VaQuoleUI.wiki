## Installation notes

Instructions below are written for **pre-compiled version** usage.

If you want to build the plugin from source code, and have no experience about it, please check the official [Plugins](https://docs.unrealengine.com/latest/INT/Programming/Plugins/index.html) documentation or [An Introduction to UE4 Plugins](https://wiki.unrealengine.com/An_Introduction_to_UE4_Plugins) wiki article.


### Install binaries

1. Download the **plugin binaries** for the latest release.
1. Copy **Plugins** folder from binaries archive **exactly** to your project directory.
1. Copy **Binaries** folder from binaries archive to your **engine's installation folder** (f.e. `D:\Unreal Engine\4.2\Engine\`) to be sure that Qt dependencies (_Qt5Core.dll_) and _UE4Editor.exe_ are located in the same folder.

**Binaries archive contains source code too - it's required to package projects**

### Turn on the plugin

1. Open **DefaultEngine.ini**
1. In **[/Script/Engine.Engine]** section add: `GameViewportClientClassName=/Script/VaQuoleUIPlugin.VaQuoleUIViewportClient`
1. In **[Plugins]** section add: `+EnabledPlugins=VaQuoleUI`

![](http://i.gyazo.com/9feff59a4f1cc356d9f2567c032f9476_1.png)

VaQuoleUI plugin requires usage of its own GameViewportClient class. I assume if you have your own custom game viewport class you should know how to handle the collision. (f.e. you can inherit `UVaQuoleUIViewportClient`)

## Add to dependencies

To force the plugin be linked to your project on shipping build you should add it to the `PrivateDependencyModuleNames` section of **YourProject.Build.cs**.

![](http://i.gyazo.com/9588d24dbab41fcd2e091fb010aa23d6_1.png)

## Enjoy the plugin

That's all, you've got the power. Now you can use the VaQuoleUI components in your project!
