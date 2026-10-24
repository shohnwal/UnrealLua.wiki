There are some restrictions that users must abide by in order for UnrealLua to work correctly.

Do not worry, for common Lua scripting these restrictions have no impact. For almost all users these restrictions should not impact anything, but be aware of these restrictions nonetheless

### Do not modify the metatable of the global table (_G)!

UnrealLua keeps the global table clean by creating a hidden table containing definitions for all usable types and custom keywords.
The __index metamethod of the global table's metatable accesses this hidden table
```Lua
-- The FHitResult struct type is not actually in the global table, but in hidden table, accessed via _G's __index metamethod
local hit = FHitResult()
-- Same with UClass accessors, like UActorComponent, they are not in the global table but the hidden internal table
local cmp = NewObject(UActorComponent)
```
### Do not modify the metatable for the lightuserdata type!
For maximum performance without memory allocation, UnrealLua uses tagged lightuserdata for passing UObject handles into Lua.
These handles rely the metatable of the lightuserdata type to work.

### Any custom lightuserdata must be 8-byte aligned!
If your C++ code pushes custom pointers as lightuserdata to Lua, you may only pass a raw 8-byte aligned pointer, meaning all lower 3 bits must be 0. UnrealLua uses the lower 3 bits of lightuserdata as tags to determine the type of the lightuserdata. If any of the lower 3 bits are 1, UnrealLua might misinterpret the lightuserdata as a handle for a UObject or UFunction.