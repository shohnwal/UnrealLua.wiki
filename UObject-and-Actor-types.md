You can easily create new UObjects and spawn Actors by calling the necessary functions in Lua scripts.

### Creating a UObject
To create a UObject, call NewObject() with the type as the first argument.
```Lua
local obj = NewObject(UActorComponent)
``` 
NewObject allows more arguments: An initialization table, the outer and a name

```Lua
-- let's say we have a script function to create a new object
function Script:CreateNewObject()
  -- create new instance of UMyUObject type, with some initialized propertíes, and 'self' as the outer
  local obj = NewObject(UMyUObject, { SomeStringProperty = "cat", SomeIntProperty = 123}, self, "OwnedMyObject")
  return obj
end
``` 

To create an instance of a Blueprint class, you need to import its type first by using the path to the Blueprint class
```Lua
local BPClass = import "/Game/FirstPerson/Objects/SpecialEffect.SpecialEffect_C"
-- a new instance of BPClass, with no init table, no outer, but a name
local obj = NewObject(BPClass, nil, nil, "MySpecialEffect")
```

### Spawning Actors

Spawning new Actors is done by accessing the World object inside the Lua state.

The argument types are:
- Actor type 
- Init table for default property values
- FTransform for spawn location
- Owner (optional)
- Instigator (optional)
- ESpawnActorCollisionHandlingMethod (optional)

```Lua
-- spawn a new character, with a custom DisplayName property value, and a spawn location
local newchar = World:SpawnActor(ACharacter, { DisplayName = "MyActor" }, FTransform({Translation = FVector{X = 100, Y = 100, Z = -500}}))
``` 

Spawning Blueprint class actors requires the same importing as with UObjects:
```Lua
local BPActorClass = import "/Game/FirstPerson/Blueprints/BPCharacter.BPCharacter_C"
-- spawn a new Blueprint actor at the default transform
local newchar = World:SpawnActor(BPActorClass, nil, FTransform())
``` 

### Property Access

@TODO

### Calling UFunctions

@TODO

### Creating Widgets

@TODO