

## `server`
```lua

-- broadcasts a message to all clients:
server.broadcast("message_name", arg1, arg2, ...)


-- broadcasts a message to only 1 client:
local username = "theLegend27"
server.unicast(username, "message_name2", a1, a2, ...)


-- Listens to messages from all clients:
server.on("client_message", function(username, ...)
    print("message from user:", username)
    print("with args:", ...)
end)


-- Filters incoming messages from clients.
-- If clients are sending bad data, or are on hacked clients,
-- this will ensure that they can't crash the server.
server.filter("move_player", function(x, y)
    if type(x) == "number" and type(y) == "number" then
        return true -- Both are numbers, it's fine!
    else
        return false -- Bad message! (This message will be discarded)
    end
end)



-- "Lazy" messaging is the same, except the message has a small chance of not arriving.
-- It's generally more efficient.
server.lazyBroadcast("set_pos", x, y)
server.lazyUnicast(username, "set_pos", x, y)

```


### `entities`
This table contains all of the entities types across all mods.<br>
The name of the entity is the same as the filename that it was defined in.
```lua
entities.player() -- creates a "player" entity

entities.block() --creates a "block" entity.
-- ETC ETC.
```


# Common API:
(This API is the same on the client side.)
```lua

group(...) --  creates a group


delay(func, time, ...)
-- After `time` seconds, calls the function `func` with arguments `(...)`

exists(ent) -- Returns true if the entity exists, and is a valid entity,
-- false otherwise.


--[[ LOCAL EVENT BUS: ]]
on("event_name", function(...)
    ... -- Adds a callback function to the local event bus
end)

call("event_name", ...) -- Emits an event to the local event bus.
-- All functions that were defined with `on` will be called.



set() -- Creates a set to store stuff in (O(1) removal and O(1) addition)
    set:add(x) -- adds item
    set:remove(x) -- removes item
    for i, item in ipairs(set.objects) do ... end--iteration 
    set:size() -- size of set
    set:clear() -- clears the set

array() -- Creates an array to store stuff in
    array:add(x) -- adds to array
    array:pop(i) -- pops from array
    array:size() -- size of array

