
Groups hold [entities](entity). <br>
Upon creation, entities are automatically put in groups. <br>
You should never manually place entities in groups; it is done for you.

Groups can be made on both server-side and client-side, (they work the same.)



## Creation:
```lua
local my_group = group("x", "y", "z")
```
^^^ This group will automatically contain all entities
with `x`, `y`, and `z` components.<br>
For example, if an entity is defined with the following components:
```lua
return {
    "x", "y", "shield", "inventory", "image", "z"
}
```
It will be placed in the group, because it has all the required `x, y, z` components.

## Usage:

Groups are often used to iterate over entities with certain charactaristics.<br>
For example, let say we wanted to iterate over all entities that should be drawn:

```lua
local draw_group = group("x", "y", "image")
-- Entities that should be drawn all have x,y, and image components.


for i, ent in ipairs(draw_group) do
    ... -- draw the ent
end


-- This also works:
for i=1, #draw_group do
    local ent = draw_group[i]
    ... -- draw the ent
end

```

We can also get the size of a group:<br>
`my_group:size() == #my_group` this is `true`



## Callbacks:

```lua

my_group:onAdded(function(ent)
    -- Callback, for whenever `ent` is added to the group
end)

my_group:onRemoved(function(ent)
    -- Callback, for whenever `ent` is removed from the group
end)


```


