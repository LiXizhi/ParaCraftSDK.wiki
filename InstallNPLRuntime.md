## Install NPL Runtime
NPL runtime allows you to run NPL/lua script from command line. such as:
```
 npls hello.lua
```
NPL runtime is useful for running short CI scripts or background service. 

## Install on Linux
* Download and compile from [NPLRuntime source code](https://github.com/LiXizhi/NPLRuntime)

## Install on Windows
The win32 executable of NPL runtime is currently released with the ParacraftSDK. Follow the steps:
* Download and install [ParacraftSDK](https://github.com/LiXizhi/ParaCraftSDK/archive/master.zip)
* Make sure you have updated to the latest version, by running `./redist/paracraft.exe` at least once
* Run `./NPLRuntime/install.bat`
* More information, please see [NPL Runtime readme](https://github.com/LiXizhi/ParaCraftSDK/tree/master/NPLRuntime)

## Example code: hello.lua
`npls hello.lua`

```
NPL.load("(gl)script/ide/System/System.lua");
local output = System.os("dir *.lua");
echo(output); -- output to log.txt
--io.write(output); -- output to std output
exit(1); -- return code
```

## Editors and Debuggers

NPL/Lua Code Editor for Visual Studio

* [NPL/Lua language service for visual studio](https://visualstudiogallery.msdn.microsoft.com/7782dc20-924a-4726-8656-d876cdbb3417): used by thousands of developers worldwide.
   * Download [Source code](https://github.com/LiXizhi/NPL)
* [NPL Debugger for visual studio](https://visualstudiogallery.msdn.microsoft.com/7ebe665c-4f1d-41fd-91e1-52176cf2d9db): set break points and attach to running NPL process.
   * Download [Source code](https://github.com/LiXizhi/NPL)
* [NPL/ParaEngine Tools](https://visualstudiogallery.msdn.microsoft.com/accd022b-ec37-4614-8c08-30e291d28bd5) for visual studio: misc tools

![NPL language service](https://i1.visualstudiogallery.msdn.s-msft.com/7782dc20-924a-4726-8656-d876cdbb3417/image/file/168690/1/npl_language_service.png)

![Editors](https://visualstudiogallery.msdn.microsoft.com/site/view/file/136918/1/peeditor2.png)

