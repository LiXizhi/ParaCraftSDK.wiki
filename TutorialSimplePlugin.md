# Create Your First Paracraft Plugin

* Get or clone ParacraftSDK from git to your local disk. It is recommended that you fork the SDK project and stay in sync with us. 
* Before you start, make sure you have run Paracraft.exe in ./redist folder to obtain a copy of Paracraft. You can also copy any paracraft installation to the ./redist folder manually.
* Run ./bin/CreateParacraftMod.bat and enter the name of your plugin, such as HelloWorld. A folder at ./_mod/HelloWorld will be generated. 
* Run ./_mod/HelloWorld/Run.bat to test your plugin with your copy of paracraft in the ./redist folder.

## Basics of Paracraft plugins
There are a few things you need to know about the plugin you just created. 

### Command line and runtime environment
If you open Run.bat with a text editor, you will see following lines.
```
@echo off 
pushd "%~dp0../../redist/" 
call "ParaEngineClient.exe" dev="%~dp0" mod="HelloWorld" isDevEnv="true"  
popd 
```
It specifies following things:
* the application is started via ParaEngineClient.exe in ./redist folder
* the 'dev' parameter specifies the development directory (which is the plugin directory ./_mod/HelloWorld/), which I will explain later. 
* the 'mod' and 'isDevEnv' parameters simply tells paracraft to load the given plugin from the development directory, so that you do not have to load it manually.

It is useful to examine './redist/log.txt' file to see if everything goes well. The first few lines of the log file shows the current runtime environment.

### Understanding File Path
When programming with NPL, the code will reference other script or asset file by relative file name. The search order of a file is as follows:
* check if file exists in the current development directory (in release time, this is the same as working directory)
* check if file exists in the search paths (by default it is the current working directory)
* check if file exists in any loaded archive files (mainXXX.PKG or ZIP files) in their loading order.
* if the file is NPL script file, look for precompiled binary file at ./bin/_filename_.o also in above places and order.
* if the file is listed in assetmanifest.txt, we will download it or open it from ./temp/cache if already downloaded.
* if none of above places are found, we will report file not found. 
Please also note, some API allows you to use specify search order, temporarily disable some places, or include certain directory like the current writable directory. Please refer to the usage of each API for details. 

### Understanding Plugin Code
When paracraft starts, it will load the file at './Mod/_plugin_name_/main.lua' for each enabled plugin. So this is the entry point of any plugin, everything else is up to the developer. 

In our example, open the entry file './_mod/HelloWorld/Mod/HelloWorld/main.lua'. Because development directory is set to '_mod/HelloWorld', so the relative path of above file is './Mod/HelloWorld/main.lua'. This is how Paracraft found the file. 

'''
local HelloWorld = commonlib.inherit(commonlib.gettable("Mod.ModBase"),commonlib.gettable("Mod.HelloWorld"));

function HelloWorld:ctor()
end

-- virtual function get mod name
function HelloWorld:GetName()
	return "HelloWorld"
end

-- virtual function get mod description 
function HelloWorld:GetDesc()
	return "HelloWorld is a plugin in paracraft"
end

function HelloWorld:init()
	LOG.std(nil, "info", "HelloWorld", "plugin initialized");
end

function HelloWorld:OnLogin()
end

-- called when a new world is loaded. 
function HelloWorld:OnWorldLoad()
end

-- called when a world is unloaded. 
function HelloWorld:OnLeaveWorld()
end

function HelloWorld:OnDestroy()
end
'''

Most plugin will register a class in the "Mod" table, like above. The class should inherit from Mod.ModBase. The class will be instantiated when paracraft starts, and its functions are called at appropriate time. 

For example, if your plugin contains custom commands or block items, you can register them in the 'init()' method.

### How to write plugin
