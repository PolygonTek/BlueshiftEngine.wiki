Blueshift Engine supports Lua script debugging using [ZeroBrane Studio](https://studio.zerobrane.com/).

## Local Debugging

In order to debug Lua script files, you have to turn on debug flag by setting console variables in the console window of the Blueshift Editor.

```
lua_debug 1
lua_debuggerServer localhost (or “127.0.0.1”)
```
1. Open the game project folder by clicking `Project/Project Directory/Choose...` in ZeroBrane Studio.

<img src="https://github.com/PolygonTek/BlueshiftEngine/wiki/images/ZeroBrane_Project_Project-Directory.png">

2. And then start debugger server by clicking `Project/Start Debugger Server`.

<img src="https://github.com/PolygonTek/BlueshiftEngine/wiki/images/ZeroBrane_Project_Start-Debugger-Server.png">

3. Set the break point by clicking next to the line number at the appropriate location in the script to be debugged.

4. Now you can debug Lua script every time you start the game in the Editor.

> To debug directly in Blueshift Player, you must set the console variables in `Config/config.cfg`, not in the editor's console window.

## Remote Debugging

If your game is running on another machine, you can debug it on the host machine via remote debugging.

Simply change the console variables in the `Config/config.cfg` of the game project.
```
lua_debug 1
lua_debuggerServer <local IP address of Zerobrane Studio is running>
```