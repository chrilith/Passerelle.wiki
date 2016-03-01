Passerelle adds some functionalities to Lua. here is the full list of the available methods.

## API List

We have changed methods name to start with a lower case to comply to the [Lua style guide](http://lua-users.org/wiki/LuaStyleGuide). If you want to still use the upper case version you should use the legacy version of the module.
- [`addPage()`](#API_addPage)
- [`getNumDevices()`](#API_getNumDevices)
- [`getVersion()`](#API_getVersion)
- [`listen()`](#API_listen)
- [`registerDeviceChangeCallback()`](#API_registerDeviceChangeCallback)
- [`removePage()`](#API_removePage)

### Obsolete
These methods will be remove in future versions of the module.
- [`Initialize()`](#API_Initialize)
- [`Release()`](#API_Release)

## Saitek Related Methods
<a name="API_addPage">
```lua
passerelle.addPage(model, index, page, activate);
```
</a>
Add a new page identified by `page` to the `model` located at `index` and activate it upon requested.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|
|`activate`|boolean      |should the page be activated        |

Compatibility: `SFIP`, `X52P`

***
<a name="API_removePage">
```lua
passerelle.removePage(model, index, page);
```
</a>
Remove a previously added page identified by `page` from the `model` located at `index`.

|Parameter |Type         |Description                         |
|----------|-------------|------------------------------------|
|`model`   |char(4)      |model code                          |
|`index`   |integer(1..n)|index of the device of type `model` |
|`page`    |integer      |numerical value to identify the page|

Compatibility: `SFIP`, `X52P`

## Utility Methods

<a name="API_getNumDevices">
```lua
passerelle.getNumDevices([model]);
```
</a>
Retreive the number of available devices of type `model` or all available devices if `model` is not specified.

|Parameter|Type   |Description|
|---------|-------|-----------|
|`model`  |char(4)|model code |

***
<a name="API_getVersion">
```lua
passerelle.getVersion(); -- >= v0.5
```
</a>
Return the current module version as a multiple result set. The table has the following structure.

|Return   |Type   |Description        |
|---------|-------|-------------------|
|R1       |string |full version number|
|R2       |integer|major version      |
|R3       |integer|minor version      |
|R4       |integer|build version      |
|R5       |integer|patch version      |

***
<a name="API_listen">
```lua
passerelle.listen();
```
</a>
Convenient function to help testing the API in the Lua Development Environement. It will suspend the script execution so that callbacks can be evaluated easily.

***
<a name="API_registerDeviceChangeCallback">
```lua
passerelle.registerDeviceChangeCallback(callback); -- >= v0.2
```
</a>
Add a device change notification callback. Pass "nil" to remove the callback.

|Parameter   |Type    |Description                         |
|------------|--------|------------------------------------|
|`callback`  |function|name of the callback function in Lua|



## Obsolete Methods

<a name="API_Initialize">
```lua
passerelle.Initialize(); -- obsolete >= v0.5
```
</a>
Previously, initialize the Saitek API.
Now does nothing. Kept for compatibility purpose only.

***
<a name="API_Release">
```lua
passerelle.Release(); -- obsolete >= v0.5
```
</a>
Previously, free resources allocated for the Saitek API.
Now does nothing. Kept for compatibility purpose only.