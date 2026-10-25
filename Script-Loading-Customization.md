In addition of just using default Lua scripts from the `/Content/Lua/DefaultScript/` directory (see [[Attaching Lua Scripts to UObjects]]), UnrealLua is capable of loading and applying scripts depending on the used Unreal Engine GameMode class for a level.

Do you want want a different Lua script depending on Singleplayer or Multiplayer game modes, perhaps to balance abilities and items?
Or perhaps have only a single game mode for which you want to apply a different script, but otherwise use the default script?
Or do you want a different script for every single different game mode? Or perhaps you want full control to assign individual scripts for any spawned UObject/AActor instance?

UnrealLua can do all of that.

### Loading different Default Scripts depending on Game Mode

Let's assume we have three game modes:
- SinglePlayer
- MPBattleRoyale
- MPDeathMatch 

We have a native C++ AMyCharacter class as well as a Blueprint class in Content/Blueprints/MyItem

The default Lua script locations, as discussed in [[Attaching Lua Scripts to UObjects]], would be in these locations:
```
/Content/Lua/DefaultScript/MyCharacter.lua
/Content/Lua/DefaultScript/Game/Blueprints/MyItem.lua
```

If we left it like this, those are the files used, regadless of the game mode used.

We want to have the SinglePlayer game mode use the default scripts for both classes. However:
- For MPBattleRoyale we want a specialized script for AMyCharcter
- For MPDeathmatch we want a specialized script for the Blueprint MyItem

To achieve this, create a new folder called `GameMode` inside the `/Content/Lua/` directory. This is the main directory containing all game mode-specialized scripts. Add another directory with the game mode name, and then use the same Lua script name conventions as for default scripts:

```
/Content/Lua/DefaultScript/MyCharacter.lua  

/Content/Lua/DefaultScript/Game/Blueprints/MyItem.lua

/Content/Lua/GameMode/MPBattleRoyale/DefaultScript/MyCharacter.lua

/Content/Lua/GameMode/MPDeathMatch/DefaultScript/Game/Blueprints/MyItem.lua
```

Now, UnrealLua will use the default script for MyCharacter, unless we play MPBattleRoyale game mode, in which case the specialized script will be picked.

The same goes for MyItem and MPDeathMatch.

### Loading Unique scripts on a per-instance basis:

UnrealLua can also give you complete control over assigning Lua scripts only to single Objects, regardless of their class. want every spawned Soldier character use the default script, but for some Soldier instances you want a completely unique script with a a fully customizable path?

No problem!

@TODO: Document