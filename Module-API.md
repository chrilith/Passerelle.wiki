Passerelle adds some functionalities to Lua. here is the full list of the available methods.

## API List

I have changed methods name to start with a lower case to match most Lua libraries. If you still want to use the upper case version you should use the legacy version of the module.

- [`addPage()`](#API_addPage)
- [`findWindow()`](#API_findWindow)
- [`getNumDevices()`](#API_getNumDevices)
- [`getVersion()`](#API_getVersion)
- [`listen()`](#API_listen)
- [`poll()`](#API_poll)
- [`registerDeviceChangeCallback()`](#API_registerDeviceChangeCallback)
- [`registerPageCallback()`](#API_registerPageCallback)
- [`registerSoftButtonCallback()`](#API_registerSoftButtonCallback)
- [`registerSoftButtonDownCallback()`](#API_registerSoftButtonDownCallback)
- [`registerSoftButtonUpCallback()`](#API_registerSoftButtonUpCallback)
- [`removePage()`](#API_removePage)
- [`setImage()`](#API_setImage)
- [`setImageFromFile()`](#API_setImageFromFile)
- [`setLed()`](#API_setLed)
- [`setMode()`](#API_setMode)
- [`setProfile()`](#API_setProfile)
- [`setString()`](#API_setString)
- [`sleep()`](#API_sleep)

### Internal Objects

Window

- [`win:capture()`](#API_winCapture)
- [`win:getSize()`](#API_winGetSize)
- [`win:isMaximized()`](#API_winIsMaximized)
- [`win:isMinimized()`](#API_winIsMinimized)
- [`win:isValid()`](#API_winIsValid)
- [`win:maximize()`](#API_winMaximize)
- [`win:minimize()`](#API_winMinimize)
- [`win:restore()`](#API_winRestore)
- [`win:setPosition()`](#API_winSetPosition)
- [`win:setSize()`](#API_winSetSize)

Bitmap

- [`bitmap:getSize()`](#API_bitmapGetSize)
- [`bitmap:gd2Str()`](#API_bitmapGd2Str)

### Constants

#### Version Information
- [`_NAME`](#API_getVersion)
- [`_VERSION`](#API_getVersion)
- [`_COPYRIGHT`](#API_getVersion)

#### Hardware Information
- [Buttons Bit Masks](Buttons-Bit-Masks)

### Obsolete Members
These methods will be remove in future versions of the module.
- [`Initialize()`](#API_Initialize)
- [`Release()`](#API_Release)

## Saitek Related Methods
<a name="API_addPage"></a>
```lua
passerelle.addPage(model, index, page, activate)
```
Adds a new page identified by `page` to the `model` located at `index` and activates it if requested.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|
|`activate`|boolean      |should the page be activated        |

Compatibility: `SFIP`, `X52P`

***
<a name="API_registerPageCallback"></a>
```lua
passerelle.registerPageCallback(model, index, callback)
```
Adds a button state change notification callback to the `model` located at `index`. Pass `nil` to remove the callback.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`callback`|function     |name of the callback function in Lua|

Compatibility: `SFIP`, `X52P`

***
<a name="API_registerSoftButtonCallback"></a>
```lua
passerelle.registerSoftButtonCallback(model, index, callback)
```
Adds a button state change notification callback to the `model` located at `index`. Pass `nil` to remove the callback.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`callback`|function     |name of the callback function in Lua|

Compatibility: `SFIP`, `X52P`

***
<a name="API_registerSoftButtonDownCallback"></a>
```lua
passerelle.registerSoftButtonDownCallback(model, index, callback) -- >= v0.2
```
Adds a button pressed notification callback to the `model` located at `index`. Pass `nil` to remove the callback.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`callback`|function     |name of the callback function in Lua|

Compatibility: `SFIP`, `X52P`

***
<a name="API_registerSoftButtonUpCallback"></a>
```lua
passerelle.registerSoftButtonUpCallback(model, index, callback) -- >= v0.2
```
Adds a button released notification callback to the `model` located at `index`. Pass `nil` to remove the callback.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`callback`|function     |name of the callback function in Lua|

Compatibility: `SFIP`, `X52P`


***
<a name="API_removePage"></a>
```lua
passerelle.removePage(model, index, page)
```
Removes a previously added page identified by `page` from the `model` located at `index`.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|

Compatibility: `SFIP`, `X52P`

***
<a name="API_setImage"></a>
```lua
passerelle.setImage(model, index, page, image, data)
```
Tries to display the `data` on the page identified by `page` on the `model` located at `index`. For now only the GD module is supported. Data is obtained for instance using [`win:capture()`](#API_winCapture) or using gd2 with `im:gd2Str(320, gd.GD2_FMT_RAW)` on a `gd.createTrueColor(320, 240)`.

|Parameter |Type         |Description                                   |
|----------|-------------|----------------------------------------------|
|`model`   |char(4)      |model code                                    |
|`index`   |integer(1..n)|index of the device of type `model`           |
|`page`    |integer      |numerical value to identify the page          |
|`image`   |integer(1)   |index of the image (always 1)                 |
|`data`    |varying      |bitmap or lua string containing the image data|

Compatibility: `SFIP`

***
<a name="API_setImageFromFile"></a>
```lua
passerelle.setImageFromFile(model, index, page, image, path[, stretch])
```
Tries to load the image (BMP or JPEG) located at `path` and display it on the page identified by `page` on the `model` located at `index`.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|
|`image`   |integer(1)   |index of the image (always 1)       |
|`path`    |string       |path to the image to be loaded      |
|`stretch` |boolean      |should the image be stretched       |

Compatibility: `SFIP`

***
<a name="API_setLed"></a>
```lua
passerelle.setLed(model, index, page, led, state)
```
Turns on or off a led at index `led` for the page identified by `page` on the `model` located at `index`.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|
|`led`     |integer      |index of the led                    |
|`state`   |boolean      |should the led be turned on         |

Compatibility: `SFIP`, `X52P`

***
<a name="API_setProfile"></a>
```lua
passerelle.setProfile(model, index, path) -- >= v0.2
```
Loads the profile located at `path` into the device. Pass `nil` to unload the profile.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`path`    |string       |path to the profile to be loaded    |

Compatibility: `X52P`

***
<a name="API_setString"></a>
```lua
passerelle.setString(model, index, page, line, str)
```
Tries to display the `str` at `line` on the page identified by `page` on the `model` located at `index`. The `X52P` can display up to 16 characters per line. If the text is longer, the line will scroll.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|
|`line`    |integer(1..3)|index of the string line            |
|`str`     |string       |text to display                     |

Compatibility: `X52P`

## Utility Methods

<a name="API_findWindow"></a>
```lua
passerelle.findWindow(class, name) -- >= v0.8
```
Tries to capture the client area of the window whose class name and window name match the specified strings. Coordinates are in percent of the client area dimensions. This method use the same parameters as the Windows [`FindWindow()`](https://msdn.microsoft.com/en-us/library/windows/desktop/ms633499.aspx) function. To find the class name and the window name you can use [WinLister](http://www.nirsoft.net/utils/winlister.html).

|Parameter|Type          |Description                   |
|---------|--------------|------------------------------|
|`class`  |string        |class name of the window      |
|`name`   |string        |window name                   |

Upon success, returns an [new object](#window-object) representing the window.

**WARNING**: if your are capturing a window in a loop, the memory usage will grow very fast because the created bitmap objects are not collected immediately by Lua. Refer to the [Lua documentation](http://www.lua.org/manual/5.1/manual.html#pdf-collectgarbage) in order to know how to track and force garbage collection when needed.

***
<a name="API_getNumDevices"></a>
```lua
passerelle.getNumDevices([model])
```
Retreives the number of available devices of type `model` or all available devices if `model` is not specified.

|Parameter|Type   |Description|
|---------|-------|-----------|
|`model`  |char(4)|model code |

***
<a name="API_getVersion"></a>
```lua
passerelle.getVersion() -- >= v0.5
```
Returns the current module version as a multiple result set. The table has the following structure.

|Return   |Type   |Description        |
|---------|-------|-------------------|
|R1       |string |full version number|
|R2       |integer|major version      |
|R3       |integer|minor version      |
|R4       |integer|build version      |
|R5       |integer|patch version      |

You can also use the new `_NAME`, `_VERSION` and `_COPYRIGHT` constants, added in v0.5.6, to get more version information.

***
<a name="API_listen"></a>
```lua
passerelle.listen()
```
Convenience function to help testing the API in the Lua development environment. It will suspend the script execution so that callbacks can be evaluated easily.

***
<a name="API_poll"></a>
```lua
passerelle.poll() -- >= 0.7
```
Executes the waiting callbacks if any.


***
<a name="API_registerDeviceChangeCallback"></a>
```lua
passerelle.registerDeviceChangeCallback(callback) -- >= v0.2
```
Adds a device change notification callback. Pass `nil` to remove the callback.

|Parameter   |Type    |Description                         |
|------------|--------|------------------------------------|
|`callback`  |function|name of the callback function in Lua|


***
<a name="API_setMode"></a>
```lua
passerelle.setMode(mode) -- >= v0.7
```
Sets the callback mode. You can choose between `CBM_DIRECT`, which is the legacy and default mode, `CBM_EVENT` for event-based polling and `CBM_FSUIPC` to work with FSUIPC (32-bit version only).

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`mode`    |integer      |model code                          |

Using FSUIPC, the offset address is `0x736D`. When you receive an event for this address you must call the [`poll()`](#API_poll) method to execute all the pending callbacks synchronously. The value has not specific meaning and should be ignored.

***
<a name="API_sleep"></a>
```lua
passerelle.sleep(time) -- >= 0.7
```
Convenience function to pause the execution for `time` milliseconds and reduce CPU usage. Useful when working with event-based callbacks.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`time`    |integer      |time to wait in milliseconds        |

## Obsolete Methods

<a name="API_Initialize"></a>
```lua
passerelle.Initialize() -- obsolete >= v0.5
```
Previously, initializes the Saitek API.
Now does nothing. Kept for compatibility purpose only.

***
<a name="API_Release"></a>
```lua
passerelle.Release() -- obsolete >= v0.5
```
Previously, frees resources allocated for the Saitek API.
Now does nothing. Kept for compatibility purpose only.

← [Back to Contents](../wiki#developing-a-lua-script)

<a name="window-object"></a>
## Window Object

The window object exposes loads of methods to control almost any opened window.

```lua
-- Find the task manager window
local win = passerelle.findWindow("TaskManagerWindow", nil);
````

***
<a name="API_winCapture"></a>
```lua
win:capture(x, y, w, h) -- >= v0.8
```
Tries to capture the client area of the related window. Coordinates are in percent of the client area dimensions

|Parameter|Type         |Description                    |
|---------|-------------|-------------------------------|
|`x`      |float(0..100) |x position of the capture in %|
|`y`      |float(0..100) |y position of the capture in %|
|`w`      |float(0..100) |width of the capture in %     |
|`h`      |float(0..100) |height of the capture in %    |

Upon success, returns an [new object](#bitmap-object) representing the window.

***
<a name="API_winGetSize"></a>
```lua
win:getSize() -- >= v0.8
```
Returns the width and height of the window client area as a multiple result set.

|Return   |Type   |Description                     |
|---------|-------|--------------------------------|
|R1       |integer|width of the window client area |
|R2       |integer|height of the window client area|

***
<a name="API_winIsMaximized"></a>
```lua
win:isMaximized() -- >= v0.8
```
Returns whether the window is maximized.

***
<a name="API_winIsMinimized"></a>
```lua
win:isMinimized() -- >= v0.8
```
Returns whether the window is minimized.

***
<a name="API_winIsValid"></a>
```lua
win:isValid() -- >= v0.8
```
Returns whether the window is a valid object.

***
<a name="API_winMaximize"></a>
```lua
win:maximize() -- >= v0.8
```
Maximizes the window if possible.

***
<a name="API_winMinimize"></a>
```lua
win:minimize() -- >= v0.8
```
Minimizes the window if possible.

***
<a name="API_winRestore"></a>
```lua
win:restore() -- >= v0.8
```
Restores the window to its previous state if possible.

***
<a name="API_winSetPosition"></a>
```lua
win:setPosition(x, y) -- >= v0.8
```
Sets the window position if possible.

|Parameter|Type        |Description                      |
|---------|------------|---------------------------------|
|`x`      |integer     |horizontal position of the window|
|`y`      |integer     |vertical position of the window  |


***
<a name="API_winSetSize"></a>
```lua
win:setSize(width, height) -- >= v0.8
```
Sets the client area size of the window if possible.

|Parameter|Type        |Description                              |
|---------|------------|-----------------------------------------|
|`width`  |integer     |width position of the window client area |
|`height` |integer     |height position of the window client area|

If the window menu is very long, it may be displayed on multiple lines when reducing the size of the window. You may have to call this function twice to properly size the window in height.

<a name="bitmap-object"></a>
## Bitmap Object

The bitmap object is internally used to handle window capture and can be exported to be used in a GD2 context.

```lua
-- Capture the task manager window
local bitmap = win.capture(0, 0, 100, 100);
````

***
<a name="API_bitmapGetSize"></a>
```lua
bitmap:getSize() -- >= v0.8
```
Returns the width and height of the bitmap as a multiple result set.

|Return   |Type   |Description         |
|---------|-------|--------------------|
|R1       |integer|width of the bitmap |
|R2       |integer|height of the bitmap|

***
<a name="API_bitmapGd2Str"></a>
```lua
bitmap:gd2Str() -- >= v0.8
```
Returns an image in the [gd2 format](http://www.promixis.com/lua/luagd/) as a Lua string using the `GD2_FMT_RAW` format.

|Return   |Type   |Description             |
|---------|-------|------------------------|
|R1       |string |image data in gd2 format|
