## Future Version

- Add `getDeviceType()`
- Add `getDeviceInstanceID()`
- Add `getSerialNumber()`
- Add window capture functionality
- Fix random crashs with Flight Simulator
- Add support for Logitech SDK (G19, G13....)
- More image formats
- Event-based callback
- Integration with FSUIPC

## WIP Version

- Overall code cleanup
- Module is now called Passerelle
- Added legacy mode for existing script authors
- Added constants for buttons and errors
- Safer code working with strings
- Better handling of potential race conditions with device info access
- Comply to (my) Lua style guide for method names
- Fixed potential crash calling an unset callback function
- Fixed initialization of multiple scripts in a same context
- Prevented partial initialization when no script slot is available

## Released

#### 20120914 - v0.5.1

- `ADDED` 64-bit version

#### 20110920 - v0.5

- `FIXED` There were a problem in the reference counter calling `Release()`. The value could be lower than 0
- `FIXED` `Release()` didn't work as expected and didn't really take care of the reference counter
- `FIXED` `SetString()` was missing in previous version!
- `FIXED` Some random crashes was occurring running Flight Simulator
- `CHANGED` `Initialize()` is now obsolete, kept for compatibility
- `CHANGED` `Release()` is now obsolete, kept for compatibility
- `ADDED` `GetVersion()` function
- `ADDED` Support for multiple script execution at a time (supposed to be thread safe)

#### 20110624 - v0.2

- `FIXED` module should be more stable now
- `FIXED` better handling of device indices when unplugged/replugged
- `CHANGED` Indices now start at 1 to comply with Lua table index
- `ADDED` `RegisterSoftButtonDownCallback(...)` function
- `ADDED` `RegisterSoftButtonUpCallback(...)` function
- `ADDED` `RegisterDeviceChangeCallback(...)` function
- `ADDED` `SetProfile(...)` function

#### 20110526 - Initial Release

← [Back to Contents](../wiki#contributing-to-the-project)