This module is provided as 32-bit and 64-bit versions and can be used in various games and softwares with a specific installation procedure. The module is based on Lua v5.1.4, may not work with newer version.

## With Lua Interpreter

If you are using the [Lua for Windows](https://code.google.com/archive/p/luaforwindows/) distribution you can install the DLL in the `clibs` folder on the installation directory.

With other version there may be no specific folder to put it in. Check the documentation of the related engine.

## With Flight Simulator and FSUIPC

FSUIPC is installed in the `Modules` folder of Flight Simulator. Copy the content of the Passerelle folder int it. If you want to use GD you should also copy the content of the GD folder.

- Create a new Lua script and put it in the 'Modules' folder.
- Launch FS and open the FSUIPC dialog
- Add a new key action to execute your Lua script

If you have installed the Lua environement, you don't need to copy GD or the Lua DLL.

Always check the latest version of FSUIPC to see if some Lua related bugs have been fixed.

You will also require the Microsoft VC2015 Runtime that you can find from the Microsoft website. This runtime is usually installed along with most recent games.

