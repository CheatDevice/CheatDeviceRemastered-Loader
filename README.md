<a name="readme-top"></a>

# CheatDevice Remastered Loader

> [!WARNING]
> This is a **Work in Progress** and is **UNTESTED**!

Plugin that loads [CheatDevice Remastered](https://github.com/Freakler/CheatDeviceRemastered) ONLY when you start GTA LCS / VCS.

## Why?

This plugin was made for some CFWs, like:

- ***PRO-C2***
- ***(L)ME 2.3***
- ***Adrenaline v7 or earlier (PSVita)***

which, unlike ***ARK-4***, ***ARK-5*** and ***Adrenaline v8+ (PSVita)***, don't have *per-game* plugins.

The problem with them is, if you have CheatDevice Remastered enabled and try to play a different game, most likely, the game will crash / have problems. That is because CheatDevice is a big plugin and clogs up a high amount of memory which games need (even if CDR isn't being used!)

So, this plugin solves that problem, it will detect IF you're playing GTA, and if you are, only THEN it'll load CheatDevice!
Hence why this plugin is really small (~3KB), unlike CheatDevice, which is gigantic (+400KB).

Besides this, it'll also load a more appropriate version of CheatDevice (Lite or Full) depending on the memory available for the system.

## How will the plugin load CheatDevice?

That'll depend on PSP model, CFW you're using and some CFW settings.

CheatDevice Remastered Lite will be loaded if:

- you're on a PSP-1000 (since those only have 32MB of RAM)
- you're using ***PRO-C2*** CFW (since `High Memory Layout` is kinda broken there)
- or if `High Memory Layout` is disabled on ***(L)ME 2.3*** or ***Adrenaline v7 or earlier (PSVita)***

## Installation

> [!WARNING]
> Do not use this with ***PPSSPP***, ***ARK-4***, ***ARK-5*** or ***Adrenaline v8+ (PSVita)***. Those have per-game plugins and do not need this plugin at all.

0. [Install CheatDevice Remastered](https://github.com/Freakler/CheatDeviceRemastered/blob/main/README.md#installation)

1. Append the following line to `ms0:/seplugins/GAME.TXT`:

```text
ms0:PSP/PLUGINS/cheatdevice_remastered/CDRCompatLoader.prx 1
```

2. Done!
<<<<<<< HEAD

## Acknowledgments

- [Freakler](https://github.com/Freakler): For developing [CheatDevice Remastered](https://github.com/Freakler/CheatDeviceRemastered) and helping with testing
- [Acid_Snake](https://github.com/JoseAaronLopezGarcia) and [GrayJack](https://github.com/GrayJack): Help with ARK-5, Epinephrine and general CFW stuff!

## License

Licensed under MIT - feel free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software.

[You can read the full LICENSE file here.](LICENSE)

<p align="right"><a href="#readme-top">Back to the top</a></p>
=======
>>>>>>> 495083826a88927b4c5edaf03117f47c799c639e
