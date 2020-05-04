Passerelle, formerly known as "Saitek Flight Panels for Lua", is a Lua module to control your gaming devices. This module has been design to allow the Saitek/Logitech [Flight Instrument Panel](https://www.logitechg.com/en-gb/products/flight/flight-simulator-instrument-panel.945-000008.html) (FIP) device and [X52 Pro](https://www.logitechg.com/en-gb/products/space/x52-pro-space-flight-simulator-controller.945-000003.html) flight stick to be controlled from Lua.

Back in 2011, the motivation was to allow Flight Simulator 2004 users to use the FIP with the simulator using Pete Dowson's [FSUIPC](http://www.fsuipc.com) and its Lua scripting capabilities. This module can now be used in a wide range of games and flight simulators integrating a Lua scripting engine.

#### Latest version

The latest version is available in the [releases page](https://github.com/chrilith/Passerelle/releases).

## A Lua Module to Control your Gaming Devices

This module is based on Lua 5.1.4 and has been widely tested with:

- Official [Lua](https://www.lua.org) distribution
- Eagle Dynamics [DCS World](https://www.digitalcombatsimulator.com/en/index.php)

With the latest version, it should work well using FSUIPC with:

- Microsoft Flight Simulator 2004
- Microsoft Flight Simulator X
- Microsoft [Flight Simulator X Steam Edition](https://store.steampowered.com/app/314160/)
- Lockheed Martin's [Prepa3D](https://www.prepar3d.com)

Any game implementing a Lua engine like Blizzard's [World of Warcraft](https://eu.battle.net/wow/en/)
should work too.

## Contents

#### Installing the Module

This section will give you a basic information on how to use a Lua script in your favorite games. In any case, always refer to the documentation provided by the script developer.

- [With the Lua Interpreter](Installing-the-Module#with-the-lua-interpreter)
- [With Flight Simulator](Installing-the-Module#with-flight-simulator)
- [With Prepar3D](Installing-the-Module#with-prepar3d)
- [With DCS Simulators](Installing-the-Module#with-dcs-simulators)
- [With X-Pane](Installing-the-Module#with-x-plane)
- [With World of Warcraft](Installing-the-Module#with-world-of-warcraft)

#### Developing a Lua Script

Lua is a very easy language to learn. If you want to create your own module and use it with you game, you'll need to know more about how to use the Passerelle API. The following sections will help you understand what can be achieved.

- [Using the Module](Using-the-Module)
 - [Compatibility with Previous Versions](Using-the-Module#compatibility-with-previous-versions)
- [Module API](Module-API)
 - [Saitek Related Methods](Module-API#saitek-related-methods)
 - [Utility Methods](Module-API#utility-methods)
 - [Window Object](Module-API#window-object)
 - [Bitmap Object](Module-API#bitmap-object)
 - [Obsolete Methods](Module-API#obsolete-methods)
 - [Using Callbacks](Using-Callbacks)

##### References

- [Device Codes](Device-Codes)
- [Buttons Bit Masks](Buttons-Bit-Masks)
- [Leds Identification](Leds-Identification)
- [Callback Modes](Using-Callbacks#callback-modes)
- [Callback Signatures](Using-Callbacks#callback-signatures)

#### Contributing to the Project

As with any Open Source project, you can contribute to this one. Do not hesitate to ask for new functionalities.

- [Cloning the Project](https://help.github.com/articles/cloning-a-repository/)
- [Building from Source](Building-from-Source)
 - [Installing Visual Studio 2015 Community](Building-from-Source#installing-visual-studio-2015-community)
 - [Installing the DirectX SDK](Building-from-Source#installing-the-directx-sdk)
 - [Installing the Lua Libraries](Building-from-Source#installing-the-lua-libraries)
 - [Importing the Saitek SDK Files](Building-from-Source#importing-the-saitek-sdk-files)
- [Using Pull Requests](https://help.github.com/articles/using-pull-requests/)
- [Roadmap](Roadmap)
 - [Future Version](Roadmap#future-version)
 - [WIP Version](Roadmap#wip-version)
 - [Released](Roadmap#released)

### Help!

- [Known Issues](Known-Issues)
- [Drivers Compatibility](Drivers-Compatibility)
- [Reporting an Issue](https://github.com/chrilith/Passerelle/issues)
- [FAQ](FAQ)
