# Contents

This mod consists of 
- one DLL ("Better-Night-Sky.dll") implementing the game logic
- one Unity Asset Bundle ("better-night-sky") containing the models and other assets.

Both are required!

The current version of both files can always be found under [Releases](https://github.com/WulfMarius/Better-Night-Sky/releases)

# ModLoader

Using this mod requires the [ModLoader](https://github.com/zeobviouslyfakeacc/ModLoaderInstaller/releases/latest) (or a similar tool) for injection into the game. Install it according to its instructions before installing this mod.

# DeveloperConsole
If you want / need to toggle between the default implementation and Better-Night-Sky, you will also want [DeveloperConsole](https://github.com/FINDarkside/TLD-Developer-Console), but this is not a strict requirement.

# Installation

Copy "Better-Night-Sky.dll" and "better-night-sky" into the "mods" folder (if you're using ModLoader).

# Removal

Delete "Better-Night-Sky.dll" and "better-night-sky" from the "mods" folder (if you're using ModLoader).

It is possible to temporarily disable Better-Night-Sky by modifying the DLLs extension to something else (e.g. ".dll_"). This will prevent the ModLoader from loading the DLL and the Asset Bundle alone will not affect anything.

Note that renaming/removing the Asset Bundle without renaming/removing the DLL will cause Better-Night-Sky to fail at startup.