UnrealLua is an Unreal Engine plugin that is composed of various modules.

You can find the modules here [[https://github.com/shohnwal/UnrealLua/tree/master/Source]]

### UnrealLua module
Main module
- manages Lua state lifetimes
- handles loading and executing Lua scripts
- handles overriding of UObject UFunctions
- contains Unreal Engine property reflection tools

### UnrealLuaCompiler module

- Compiles Lua scripts in /Content/Lua/UnrealTypes/ into Unreal Engine types like UClass, UScriptStruct and UEnum
- Manages compiled types lifetimes
- Manages backups in case of compilation failures

### UnrealLuaEditor module

Editor-only module
- Contains Blueprint nodes for accessing Lua scripts

### UnrealLuaFileSystem module

- Contains a file system manage for handling .lua files in the in-app Lua Script Editor
- Observes external file changes in the /Content/Lua/ folder

### UnrealLuaTools module

- Contains Slate widgets for in-App UI elements, for editing object values during gameplay
- Contains Lua Script Editor
- Contains Lua Script syntax parser

### UnrealLuaVM module

- Contains actual Lua VM headers and binaries (current version: Lua 5.5)