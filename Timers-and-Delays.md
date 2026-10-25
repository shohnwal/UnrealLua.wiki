Timers and Delays are handled very similar to Unreal Engine's versions:
- Timers can be set on a loop to repeatedly call a function in intervals
- Delays are one-time fire-and-forget timers that execute after the given timeframe

Timers can either be set from a UObject that wants a callback, or by using World. The signature is
```Lua
-- using a UObject
local handle = obj:SetTimer(callbackFuncName: string, interval: float, shouldLoop: bool, initialDelay: float, <callback args>... )

-- using World, needs a target as first argument
local handle = obj:SetTimer(target: UObject, callbackFuncName: string, interval: float, shouldLoop: bool, initialDelay: float, <callback args>... )
```

Example:
```Lua
-- A normal script for an Actor
local Script = {}

function Script:ReceiveBeginPlay()
  --can be initiated from UObject
  --Params : Callback (function name or function), interval, shouldLoop, initialdelay, {additionalArgs}
  --Returns : Timer handle
  self.TimerHandle = self:SetTimer("OnTimer", 4, true, 4, "selfTimer")

  --Can be set via World
  --Params : UObject, Callback (str or function), interval, shouldLoop, initialdelay, {additionalArgs}
  --Returns : Timer handle
  self.TimerHandle = World:SetTimer(self, "OnTimer", 5, true, 5, "worldTimer")

  --One-time timers can also be done via Delay
  --Params : UObject, Callback (str or function), interval, {additionalArgs}
  --Returns : Timer handle
  self.TimerHandle = self:Delay("OnDelay", 3, FVector(1,2,3))

  self.TimerHandle = World:Delay(self, "OnDelay", 5, "meow", true)
end

function Script:OnTimer(arg)
  assert(utype(arg) == "string")
  if arg == "selfTimer" then
    --timer set via self
  else if arg == "worldTimer" then
    --timer set via world
  end
end

function Script:OnDelay(arg1, arg2)
  if utype(arg1) == "FVector" then
    assert(arg1 == FVector(1,2,3)
    assert(arg2 == nil)
  else if utype(arg1) == "string" then
    assert(arg1 == "meow")
    assert(arg2 == true)
  end
end

```

To clear a timer or delay, call ClearTimer using the handle
```Lua
local handle = obj:SetTimer("OnTimer", 4, true, 4, "selfTimer")

obj:ClearTimer(handle)

-- alternatively, call on World
World:ClearTimer(handle)
```