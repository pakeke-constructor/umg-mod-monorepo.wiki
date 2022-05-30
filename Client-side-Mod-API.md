

### `audio`
same as love API <br>
### `graphics` 
same as love API <br>
### `keyboard`
same as love API <br>
### `mouse`
same as love API <br>

--------------------------------------

### `assets`
All images and sounds are automatically loaded in, and images are put in a texture atlas.<br>
All you need to do is put them in the `assets` folder.<br>
`assets.images` images are stored here, via their filename (minus extension)<br>
`assets.sounds` sounds are stored here, via their filename (minus extension)<br>

-----------------------------------------------------

### `client`
```lua

-- Listen to messages from the server:
client.on("server_event", function(a1, a2, ...)
    print("server event happened, with args:", a1, a2, ...)
end)


-- Send a message to the server:
client.send("player_use_ability", ability_type)

-- (The event names are compressed into integers before sending across)




-- Send a "lazy" message to the server:
client.lazySend("player_move_to", x, y)
-- this message has a small chance of not arriving, but it's more efficient.
-- (Great for stuff like player movement, since it's constantly updating)


```


# __COMMON API:__
(This API is the same on the server side.)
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

```