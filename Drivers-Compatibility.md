If you are running a 64-bit version of Windows, there are some known compatibility issues depending on the driver you are using. Newer versions of the 64-bit driver will not install the required 32-bit dependencies and you will not be able to use this module the host application runs a 32-bit version of Lua.

Here is a list of currently tested drivers:

| Driver                      | 32-bit | 64-bit |
|-----------------------------|--------|--------|
| **FIP v7.0.39.0 (Saitek)**  |  Yes   |  Yes   |
| FIP v7.0.47.1 (MadCatz)     |  No    |  Yes   |
| FIP v8.0.132.0 (Logitech)   |  No    |  Yes   |

← [Back to Contents](../wiki#contributing-to-the-project)