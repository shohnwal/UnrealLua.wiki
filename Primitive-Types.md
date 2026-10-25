UnrealLua supports all basic Lua types. However, when creating a container (Array, Map or Set), see [[Array, Set, Map Containers]] that contains a primitive, you need to specify which primitive you want. The following types are supported:

Boolean types
- boolean

Integer types
- byte
- int8, int16, int32, int64
- uint8, uint16, uint32, uint64

Floating point types
- float, double

String types
- FString, FName

Example:
```Lua
local arr = TArray(FName)
local set = TSet(uint64)
local map = TMap(FString, float)
```

In addition, you may also call the number primitives to clamp values to that type range
```Lua
local largeNumber = 10000000
-- calling uint8() clamps that number in the number range of that type
local clamped = uint8(largeNumber)
assert(clamped == 255)
```
