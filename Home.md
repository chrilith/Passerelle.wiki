# Welcome to the Passerelle Wiki!

*Passerelle*, formerly known as "Saitek Flight Panels for Lua", is a Lua module to control your gaming devices. This module has been design to allow the Saitek [Flight Instrument Panel](http://www.saitek.com/uk/prod/fip.html) (FIP) device and [X52 Pro](http://www.saitek.com/uk/prod/x52pro.html) flight stick to be controlled from Lua.

Back in 2011, the motivation was to allow Flight Simulator 2004 users to use the FIP with the simulator using Pete Dowson's [FSUIPC](http://www.schiratti.com/dowson.html) and its Lua scripting capabilities. This module can now be used in a wide range of games and flight simulators integrating a Lua scripting engine.

## A Lua module to control your gaming devices

This module is based on Lua 5.1.4 and has been widely tested with:

- Official [Lua](http://www.lua.org) distribution
- Eagle Dynamics [DCS series](http://www.digitalcombatsimulator.com/en/index.php)

There are currently some random crashes in FS-based simulators but it will be fixed in the next version with a full integration with FSUIPC and will work with:

- Microsoft Flight Simulator 2004
- Microsoft Flight Simulator X
- Microsoft [Flight Simulator X Steam Edition](http://store.steampowered.com/app/314160/)
- Lockheed Martin's [Prepa3D](http://www.prepar3d.com)

Any game implementing a Lua engine like Blizzard's [World of Warcraft](http://eu.battle.net/wow/en/)
should work too.

## Contents

#### Installing the Module

- [With the Lua Interpreter](Installing-the-Module#with-the-lua-interpreter)
- [With Flight Simulator](Installing-the-Module#with-flight-simulator)
- [With Prepar3D](Installing-the-Module#with-prepar3d)
- [With DCS Simulators](Installing-the-Module#with-dcs-simulators)
- [With X-Pane](Installing-the-Module#with-x-plane)
- [With World of Warcraft](Installing-the-Module#with-world-of-warcraft)

#### Developing a Lua Script

- [Using the Module](Using-the-Module)
- [Module API](Module-API)
 - [Saitek Related Methods](Module-API#saitek-related-methods)
 - [Utility Methods](Module-API#utility-methods)
 - [Obsolete Methods](Module-API#obsolete-methods)

##### References

- [Device Codes](Device-Codes)
- [Buttons Mask](Buttons-Mask)
- [Leds Identification](Leds-Identification)

#### Forking the Project

- [Building from Source](Building-From-Source)
