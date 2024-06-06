Welcome to the JASM wiki!

Creating this wiki to document choices and the workings of certain features.

JASM writes logs and notifications to the `log.txt` file in the logs folder in the root of the JASM folder. This can be useful to check if something weird happens.

JASM stores app related settings here `%LocalAppData%\JASM`. This includes personal settings, presets, and mod download cache. **These settings are not meant to edited manually.**

JASM stores tmp files here `%LocalAppData%\Temp\JASM_TMP` this folder is deleted on shutdown.


### Elevator

The elevator service was created because I didn't like the idea of my application running as an administrator. So wouldn't it be cool to have a side process with specific commands that instead handle all administrator related stuff, like refreshing mods in Genshin.