UnrealLua automatically registers all C++ UEnum types.
Enum types are prefixed with an 'E' and you can access its values like any table field.
The Enum fields also support conversion to integers and strings

```Lua
-- get an UEnum value handle
local event = ETriggerEvent.Started

-- the # operator gives numerical value of the enum value handle
assert(#event == 2)

-- conversion to string provides a namespaced string
assert(tostring(event) == "ETriggerEvent::Started")
```

@TODO: Enum methods