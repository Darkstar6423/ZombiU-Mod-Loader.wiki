Every mod that runs through the loader exists inside of its own folder within the mods folder. As such all assets that the mod relies on will be located inside of this folder as well. In terms of adding assets to your mod, your free to structure it how you want. However, there are certain things that have to remain the same in order for your mod to function properly.

Below is a layout of how your mod folder should look:
```
mods
└── mymod
    ├── mod.dll
    └── layout
        └── layout.html
```
* mod.dll: This is the file that contains your code. It goes into the root folder of your mod and must be named "mod.dll". You are free to chain load other dlls from this one if you want to use external libraries.
* Layout: The layout folder is where your files for your mods preview are placed. This is only used in the launcher and not in Zombi itself.
* layout.html: The Layout.html file is what the launcher looks for when loading your preview. It is written in basic html

These are the only files necessary for running your mod, once setup the launcher will pick up your mod as the folder name that you gave it. Your mod name can be anything that you can name a folder.