If Passerelle has been installed properly, you should be able to enable its fonctionalities using:

```lua
require("passerelle");
print(passerelle.getNumDevices());
```

If you want to put it in another place, use:

```lua
local lib = package.loadlib("D:\\path\\\to\\passerelle.dll","luaopen_passerelle");
if (lib) then
	lib();
else
	print("error");
end

print(passerelle.getNumDevices());
```

## Compatibility with Previous Version

A legacy version is provided in order to test the latest version of Passerelle.

← [Back to Contents](../wiki#developing-a-lua-script)