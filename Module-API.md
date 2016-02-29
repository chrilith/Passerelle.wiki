Passerelle adds some functionalities to Lua. here is the full list of the available methods.

## API List
- [`addPage()`](#API_addPage)
- [`removePage()`](#API_removePage)

## Saitek Related Methods
<a name="API_addPage">
```lua
passerelle.AddPage(model, index, page, activate);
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
passerelle.RemovePage(model, index, page);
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

```lua
passerelle.GetNumDevices([model]);
```
Retreive the number of available devices of type `model` or all available devices if `model` is not specified.

|Parameter|Type   |Description|
|---------|-------|-----------|
|`model`  |char(4)|model code |

***
```lua
passerelle.GetVersion(); -- >= v0.5
```
Return the current module version as a multiple result set. The table has the following structure.

|Return   |Type   |Description        |
|---------|-------|-------------------|
|R1       |string |full version number|
|R2       |integer|major version      |
|R3       |integer|minor version      |
|R4       |integer|build version      |
|R5       |integer|patch version      |

***
```lua
passerelle.Listen();
```
Convenient function to help testing the API in the Lua Development Environement. It will suspend the script execution so that callbacks can be evaluated easily.

***
```lua
passerelle.RegisterDeviceChangeCallback(callback); -- >= v0.2
```
Add a device change notification callback. Pass "nil" to remove the callback.

|Parameter   |Type    |Description                         |
|------------|--------|------------------------------------|
|`callback`  |function|name of the callback function in Lua|



## Obsolete Methods

```lua
passerelle.Initialize(); -- obsolete >= v0.5
```
Previously, initialize the Saitek API.
Now does nothing. Kept for compatibility purpose only.

***
```lua
passerelle.Release(); -- obsolete >= v0.5
```
Previously, free resources allocated for the Saitek API.
Now does nothing. Kept for compatibility purpose only.