UnrealLua supports creating and using Unreal Structs, such as FHitResult or FVector. Any C++ struct type marked with the usual Unreal Engine USTRUCT() macro is usable and any Blueprint-based struct type can be used as well.

### Simple Instantiation

To instantiate a native (C++) struct with default property values, simply call the datatype name
```Lua
local hit = FHitResult()
local vec = FVector()
```
UnrealLua automatically registers all native struct types and makes them available by using their name with a 'F'-prefix.

To avoid memory bloat, UnrealLua does NOT automatically register Blueprint struct assets. To instantiate a Blueprint struct, you have to import it first by using the 'import' keyword and the path to the struct asset
```Lua
-- 'myStructAsset' contains a struct type definition for the imported type
local myStructAsset = import "/Game/FirstPerson/Structs/BPTestStruct.BPTestStruct"

-- create an instance of the imported type
local myStructInstance = myStructAsset()
```

### Reading and Writing Properties

You can access any properties of structs by using the corresponding property names
```Lua
local vec = FVector()
vec.X = 3.14
vec.Y = 1
vec.Z = vec.X + vec.Z
```

Field access can also be chained

```Lua
local hit = FHitResult()
-- 'Location' is a FVector struct property of FHitResult
hit.Location.X = 100
```

### Instantiation with values

To pass in values during construction, pass in the values in order of the properties.
Any non-assigned values will receive default values
```Lua
-- creates a FVector with X=1, Y=2, Z=3 and uses it
-- as an argument for the hitresult
local vec = FVector(1,2,3)
-- FhitResult with Faceindex=1, Time = 0, Distance = 1 and Location = vec,
-- the remaining properties get default-initialized
local hit = FHitResult(1, 0.0, 1.0, vec)

-- or in one line
local hit2 = FHitResult(1, 0.0, 1.0, FVector(1,2,3))
```

Alternatively, you can also use a table for named property initialization.
Any property not named in the table will be default-initialized
```Lua
-- named table can name properties in any order
local vec = FVector({X = 1, Z = 3, Y = 2})
-- only assigns custom vaues to 'Distance' and 'Location' properties
-- all other properties will contain default values
local hit = FHitResult({Distance = 5.0, Location = vec})

-- you can also mix ordered- and named property initialization
-- initialize first property ('X') with value 5, 'Z' will be initialized with 3, rest gets default values
local vec2 = FVector({5, Z = 3})
```

If a to-be-initialized property is a struct property, you may omit the data type and UnrealLua will figure out the table-struct type conversion for you. This allows you to initialize (nested) structs without having to type the datatype name for the nested types.
```Lua
-- 'Location' is a struct property with 'FVector' type, a table is sufficient enough to initialize it
-- order-based initialization via integer keys
local hit = FHitResult({Location = { 1, 2, 3 }, Distance = 5.0})

-- named initialization
local hit2 = FHitResult({Location = {X = 1, Z = 3, Y = 2}, Distance = 5.0})
```