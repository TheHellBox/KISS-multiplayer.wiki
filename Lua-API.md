# KissMP Lua Documentation

## Introduction
KissMP server uses lua as language used for creating addons.
Keep in mind that server in KissMP doesn't do much, most of the stuff is done by clients.
Server just passes some data between clients.
However, it doesn't mean that server can't do something. You can still control quite a lot of things,
mostly by dictating clients what they should do.
For this reason, lots of stuff can be done with connection:sendLua() command. For example, built in
vehicle:setPositionRotation function uses sendLua as backend.
You can display UI, messages, modify input and change time by just sending small lua commands.

# API
## Vehicle
Vehicle object represents vehicle that was spawned by one of the clients. It has owner, transform, and it's information.
You can acess transform by
```lua
vehicle:getTransform()
```
And data by
```lua
vehicle:getData()
```
Data stores all of the information about the vehicle. It's name, parts config, color, etc
Transform stores information about object's position, rotation, velocity, angular velocity.

Here's a list of methods avaiable for transform

- getPosition()
- getRotation()
- getVelocity()
- getAngularVelocity()

And here's a list of methods avaiable for data

- getInGameID()
- getID()
- getColor()
- getPalete0()
- getPalete1()
- getPlate()
- getName()
- getOwner()
- getPartsConfig()

Vehicle itself has methods
- getTransform()
- getData()
- remove()
- reset()
- setPositionRotation(x, y, z, xr, yr, zr, w) (Rotation is in quaternion form)
- sendLua(string lua_command)

## Connection
Here's a list of methods an connection object has:
- getID()
- getIpAddr()
- getSecret()
- getCurrentVehicle()
- getName()
- sendChatMessage(string message)
- kick(string reason)
- sendLua(string lua_command)

`getSecret`
Returns player unique and secure identifier. WARNING: NEVER EXPOSE TO CLIENT SIDE!

## Hooks
You can register a hook by running
```lua
hooks.register("HookName", "Subname", function(arguments)
    return value
end)
```
Keep in mind that subname has to be unique.

Default hooks include
- OnChat(int client_id, string message)
  returns string - modified message 
  
- Tick()
- OnStdIn(string input)
- OnVehicleRemoved(vehicle_id, client_id)
- OnVehicleSpawned(vehicle_id, client_id)
- OnVehicleResetted(vehicle_id, client_id)
- OnPlayerConnected(client_id)
- OnPlayerDisconnected(client_id)

### Examples
```lua
function string.startswith(input, start)
   return string.sub(input,1,string.len(start))==start
end

hooks.register("OnChat", "HomeCommand", function(client_id, message)
    local vehicle_id = connections[client_id]:getCurrentVehicle()
    if not vehicles[vehicle_id] then return end
    local vehicle = vehicles[vehicle_id]
    if message == "/home" then
      vehicle:setPositionRotation(0, 0, 0, 0, 0, 0, 1)
    end
    if message == "/reset" then
      vehicle:reset()
    end
    if message == "/remove" then
      vehicle:remove()
    end
    if message == "/kick_me" then
      connections[client_id]:kick("Kick reason")
    end
    if string.startswith(message, "/send_me_lua") then
      local message = message:gsub("%/send_me_lua", "")
      connections[client_id]:sendLua(message)
    end
    if string.startswith(message, "/send_me_msg") then
      local message = message:gsub("%/send_me_msg", "")
      connections[client_id]:sendChatMessage(message)
    end
end)
```

```lua
local vote = {
  victim = nil,
  votes = {},
  end_time = 0
}

local function startswith(input, start)
   return string.sub(input,1,string.len(start))==start
end

local function count_players()
  local i = 0
  for _, _ in pairs(connections) do
    i = i + 1
  end
  return i
end

hooks.register("OnChat", "VoteKick", function(client_id, message)
    local initiator = connections[client_id]
    if startswith(message, "/votekick") then
      if not vote.victim then
        local victim = message:gsub("%/votekick ", "")
        for _, client in pairs(connections) do
          if victim == client:getName() then
            vote.victim = client:getID()
            vote.end_time = os.clock() + 30
            send_message_broadcast(initiator:getName().." has started a vote to kick "..client:getName())
            send_message_broadcast("Type /vote to vote")
            local votes_needed = count_players() / 2
            send_message_broadcast(math.floor(votes_needed).." votes are needed")
          else
            initiator:sendChatMessage("No such player")
          end
        end
      else
        initiator:sendChatMessage("Wait until the current vote ends")
      end
    end
    if startswith(message, "/vote") then
      if not vote.votes[initiator:getID()] then
        vote.votes[initiator:getID()] = true
      else
        initiator:sendChatMessage("You have already voted!")
      end
    end
end)

hooks.register("Tick", "VoteTimer", function(client_id, message)
    if vote.victim and (os.clock() > vote.end_time) then
      local votes_count = 0
      for _, _ in pairs(vote.votes) do
        votes_count = votes_count + 1
      end
      if votes_count > (count_players() / 2) then
        local victim = connections[vote.victim]
        if victim then
          victim:kick("You have been kicked by vote results")
          send_message_broadcast(victim:getName().." has been kicked by vote results")
        end
      else
        send_message_broadcast("Vote has failed")
      end
      vote.victim = nil
      vote.votes = {}
    end
end)
```

```lua
hooks.register("OnStdIn", "ListVehiclesCommand", function(input)
    if input == "/list_vehicles" then
      for vehicle_id, vehicle in pairs(vehicles) do
        local position = vehicle:getTransform():getPosition()
        print("Vehicle "..vehicle_id..": "..position[1]..", "..position[2]..", "..position[3])
      end
    end
end)
```

## Globals
- SERVER_TICKRATE
- SERVER_NAME
- MAX_PLAYERS
- MAX_VEHICLES_PER_CLIENT
- MPSC_CHANNEL_SENDER
- hooks

## Global functions
- send_message_broadcast(string)
- encode_json(table)
- encode_json_pretty(table)
- decode_json(string)