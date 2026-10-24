UnrealLua supports the same container types as Unreal Blueprint: Array, Set and Map.

### Array
To use arrays, call TArray() with the desired datatype
```Lua
-- create an array of int32 elements
local arr = TArray(int32)
-- you can also use the string name of the inner datatype
local arr2 = TArray('int32')
-- Any Blueprint-supported datatype is supported as inner elements
local objArr = TArray(UObject)
local charArr = TArray(ACharacter)
local vecArr = TArray(FVector)
local nameArr = TArray(FName)
local strArr = TArray(FString)
local boolArr = TArray(boolean)
```

You may use a table as second argument for initial elements
```Lua
-- create an array with three strings
local numArr = TArray(FString, {"Alice", "Bob", "Eve"})
-- create an array with two vectors, you can choose and mix which struct init method to use
local vecArr = TArray(FVector, {FVector(1,2,3), FVector({X = 2, Z = 50, Y = 3})})
```

You may use the 'utype' function to query for the array datatype
```Lua
local arr = TArray(int32)
local arrType = utype(arr) -- returns 'TArray'
local fullArrType = utype(arr, true) -- returns 'TArray<int32>'
local elementType = utype(arr, 1) -- get 'first' inner type (array only has one), returns 'int32'
```
@TODO : Array methods

### Set
Just like arrays, you have to provide one datatype when creating a new set

```Lua
local set = TSet(int32)
local setWithInitElements = TSet(FName, {"Alice", "Bob"})
```

You may use the 'utype' function to query for the set datatype
```Lua
local set = TSet(FName)
local setType = utype(set) -- returns 'TSet'
local fullSetType = utype(set, true) -- returns 'TSet<FName>'
local elementType = utype(set, 1) -- get 'first' inner type (TSet only has one), returns 'FName'
```

@TODO : Set methods

### Map
Maps require two datatypes during construction, the first for the key type and the second for the value type
```Lua
local map = TMap(FName, UActorComponent)
```

Datatype querying works the same, but you may also query for the key and value seperately
```Lua
local map = TMap(int32, boolean)
local mapType = utype(map) -- returns 'TMap'
local fullMapType = utype(map, true) -- returns 'TMap<int32, boolean>'
local elementType = utype(map, 1) -- get 'first' inner type (Key), returns 'int32'
local elementType = utype(map, 2) -- get 'second' inner type (Value), returns 'boolean'
```


@TODO : Map methods