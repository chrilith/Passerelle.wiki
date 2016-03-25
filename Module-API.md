Passerelle adds some functionalities to Lua. here is the full list of the available methods.

## API List

I have changed methods name to start with a lower case to match most Lua libraries. If you still want to use the upper case version you should use the legacy version of the module.

- [`addPage()`](#API_addPage)
- [`captureWindow()`](#API_captureWindow)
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
- [`win:minimize()`](#API_winMinimize)
- [`win:minimized()`](#API_winMinimized)
- [`win:position()`](#API_winPosition)
- [`win:restore()`](#API_winRestore)
- [`win:size()`](#API_winSize)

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
<a name="API_addPage">
```lua
passerelle.addPage(model, index, page, activate)
```
</a>
Adds a new page identified by `page` to the `model` located at `index` and activates it if requested.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|
|`activate`|boolean      |should the page be activated        |

Compatibility: `SFIP`, `X52P`

***
<a name="API_registerPageCallback">
```lua
passerelle.registerPageCallback(model, index, callback)
```
</a>
Adds a button state change notification callback to the `model` located at `index`. Pass `nil` to remove the callback.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`callback`|function     |name of the callback function in Lua|

Compatibility: `SFIP`, `X52P`

***
<a name="API_registerSoftButtonCallback">
```lua
passerelle.registerSoftButtonCallback(model, index, callback)
```
</a>
Adds a button state change notification callback to the `model` located at `index`. Pass `nil` to remove the callback.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`callback`|function     |name of the callback function in Lua|

Compatibility: `SFIP`, `X52P`

***
<a name="API_registerSoftButtonDownCallback">
```lua
passerelle.registerSoftButtonDownCallback(model, index, callback) -- >= v0.2
```
</a>
Adds a button pressed notification callback to the `model` located at `index`. Pass `nil` to remove the callback.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`callback`|function     |name of the callback function in Lua|

Compatibility: `SFIP`, `X52P`

***
<a name="API_registerSoftButtonUpCallback">
```lua
passerelle.registerSoftButtonUpCallback(model, index, callback) -- >= v0.2
```
</a>
Adds a button released notification callback to the `model` located at `index`. Pass `nil` to remove the callback.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`callback`|function     |name of the callback function in Lua|

Compatibility: `SFIP`, `X52P`


***
<a name="API_removePage">
```lua
passerelle.removePage(model, index, page)
```
</a>
Removes a previously added page identified by `page` from the `model` located at `index`.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|

Compatibility: `SFIP`, `X52P`

***
<a name="API_setImage">
```lua
passerelle.setImage(model, index, page, image, data)
```
</a>
Tries to display the `data` on the page identified by `page` on the `model` located at `index`. For now only the GD module is supported. Data is obtained for instance using [`captureWindow()`](#API_captureWindow) or using gd2 with `im:gd2Str(320, gd.GD2_FMT_RAW)` on a `gd.createTrueColor(320, 240)`.

|Parameter |Type         |Description                                   |
|----------|-------------|----------------------------------------------|
|`model`   |char(4)      |model code                                    |
|`index`   |integer(1..n)|index of the device of type `model`           |
|`page`    |integer      |numerical value to identify the page          |
|`image`   |integer(1)   |index of the image (always 1)                 |
|`data`    |varying      |bitmap or lua string containing the image data|

Compatibility: `SFIP`

***
<a name="API_setImageFromFile">
```lua
passerelle.setImageFromFile(model, index, page, image, path[, stretch])
```
</a>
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
<a name="API_setLed">
```lua
passerelle.setLed(model, index, page, led, state)
```
</a>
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
<a name="API_setProfile">
```lua
passerelle.setProfile(model, index, path) -- >= v0.2
```
</a>
Loads the profile located at `path` into the device. Pass `nil` to unload the profile.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`path`    |string       |path to the profile to be loaded    |

Compatibility: `X52P`

***
<a name="API_setString">
```lua
passerelle.setString(model, index, page, line, str)
```
</a>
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

<a name="API_captureWindow">
```lua
passerelle.captureWindow(class, name, x, y, w, h) -- >= v0.8
```
</a>
Tries to capture the client area of the window whose class name and window name match the specified strings. Coordinates are in percent of the client area dimensions. This method use the same parameters as the Windows [`FindWindow()`](https://msdn.microsoft.com/en-us/library/windows/desktop/ms633499.aspx) function. To find the class name and the window name you can use [WinLister](http://www.nirsoft.net/utils/winlister.html).

|Parameter|Type          |Description                   |
|---------|--------------|------------------------------|
|`class`  |string        |class name of the window      |
|`name`   |string        |window name                   |
|`x`      |float(0..100) |x position of the capture in %|
|`y`      |float(0..100) |y position of the capture in %|
|`w`      |float(0..100) |width of the capture in %     |
|`h`      |float(0..100) |height of the capture in %    |

Upon success, returns an [new object](#bitmap-object) representing the captured content.

**WARNING**: if your are capturing a window in a loop, the memory usage will grow very fast because the created bitmap objects are not collected immediately by Lua. Refer to the [Lua documentation](http://www.lua.org/manual/5.1/manual.html#pdf-collectgarbage) in order to know how to track and force garbage collection when needed.

***
<a name="API_getNumDevices">
```lua
passerelle.getNumDevices([model])
```
</a>
Retreives the number of available devices of type `model` or all available devices if `model` is not specified.

|Parameter|Type   |Description|
|---------|-------|-----------|
|`model`  |char(4)|model code |

***
<a name="API_getVersion">
```lua
passerelle.getVersion() -- >= v0.5
```
</a>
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
<a name="API_listen">
```lua
passerelle.listen()
```
</a>
Convenience function to help testing the API in the Lua development environment. It will suspend the script execution so that callbacks can be evaluated easily.

***
<a name="API_poll">
```lua
passerelle.poll() -- >= 0.7
```
</a>
Executes the waiting callbacks if any.


***
<a name="API_registerDeviceChangeCallback">
```lua
passerelle.registerDeviceChangeCallback(callback) -- >= v0.2
```
</a>
Adds a device change notification callback. Pass `nil` to remove the callback.

|Parameter   |Type    |Description                         |
|------------|--------|------------------------------------|
|`callback`  |function|name of the callback function in Lua|


***
<a name="API_setMode">
```lua
passerelle.setMode(mode) -- >= v0.7
```
</a>
Sets the callback mode. You can choose between `CBM_DIRECT`, which is the legacy and default mode, `CBM_EVENT` for event-based polling and `CBM_FSUIPC` to work with FSUIPC (32-bit version only).

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`mode`    |integer      |model code                          |

Using FSUIPC, the offset address is `0x736D`. When you receive an event for this address you must call the [`poll()`](#API_poll) method to execute all the pending callbacks synchronously. The value has not specific meaning and should be ignored.

***
<a name="API_sleep">
```lua
passerelle.sleep(time) -- >= 0.7
```
</a>
Convenience function to pause the execution for `time` milliseconds and reduce CPU usage. Useful when working with event-based callbacks.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`time`    |integer      |time to wait in milliseconds        |

## Obsolete Methods

<a name="API_Initialize">
```lua
passerelle.Initialize() -- obsolete >= v0.5
```
</a>
Previously, initializes the Saitek API.
Now does nothing. Kept for compatibility purpose only.

***
<a name="API_Release">
```lua
passerelle.Release() -- obsolete >= v0.5
```
</a>
Previously, frees resources allocated for the Saitek API.
Now does nothing. Kept for compatibility purpose only.

← [Back to Contents](../wiki#developing-a-lua-script)

## Bitmap Object

The bitmap object is internally used to handle window capture and can be exported to be used in a GD2 context.

```lua
-- Capture the task manager window
local bitmap = passerelle.captureWindow("TaskManagerWindow", nil, 0, 0, 100, 100);
````

***
<a name="API_bitmapGetSize">
```lua
bitmap:getSize() -- >= v0.8
```
</a>
Returns the width and height of the bitmap as a multiple result set.

|Return   |Type   |Description         |
|---------|-------|--------------------|
|R1       |integer|width of the bitmap |
|R2       |integer|height of the bitmap|

***
<a name="API_bitmapGd2Str">
```lua
bitmap:gd2Str() -- >= v0.8
```
</a>
Returns an image in the [gd2 format](http://www.promixis.com/lua/luagd/) as a Lua string using the `GD2_FMT_RAW` format.

|Return   |Type   |Description             |
|---------|-------|------------------------|
|R1       |string |image data in gd2 format|
