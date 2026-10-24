There are some restrictions that users must abide by in order for UnrealLua to work correctly.

Do not worry, for almost any user doing Lua scripting these restrictions have no impact since the restrictions only apply to very specific cases. But it helps to be aware of these restrictions nonetheless.

### Do not modify the metatable of the global table (_G)!

UnrealLua keeps the global table clean by creating an internal hidden table containing definitions for all usable Unreal Engine types and custom keywords. The __index metamethod of the global table's metatable accesses this hidden table
```Lua
-- The FHitResult struct type is not actually in the global table, but in a hidden table, accessed via _G's __index metamethod
local hit = FHitResult()
-- Same with UClass accessors, like UActorComponent, they are not in the global table but the hidden internal table
local cmp = NewObject(UActorComponent)
-- same goes for UEnums or special keywords like 'import' or 'utype' (see the corresponding wiki pages for details)
```
If you modify _G's metatable, Lua scripts will no longer be able to find the Unreal Engine type definitions.

### Do not modify the metatable for the light userdata type!
For maximum performance without memory allocation, UnrealLua uses tagged light userdata values for passing UObject handles into Lua.
These handles rely the metatable of the light userdata type to work. Do not modify the metatable for the light userdata type!

**Note:** This restriction does not affect (full) userdata and usertypes, you may use (full) userdata as you wish.

### Any custom light userdata must be 8-byte aligned!

If your C++ code pushes custom pointers as light userdata to Lua, you may only pass a raw 8-byte aligned pointer, meaning all lower 3 bits must be 0! UnrealLua uses the lower 3 bits of light userdata as tags to determine the type of the light userdata. If any of the lower 3 bits contain a 1 bit, UnrealLua will misinterpret the light userdata as a handle for a UObject, UFunction or Enum.