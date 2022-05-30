
Groups hold [entities](entity.md). 
Upon creation, entities are automatically put in groups.

You should never manually place entities in groups; it is done for you.

Groups can be made on both server-side and client-side; (they work the same)



## Usage:
```lua
local my_group = group("x", "y", "z")
```
^^^ This group will automatically contain all entities
with `x`, `y`, and `z` components.

For example, if an entity is defined as so:
```lua
return {
    "x", "y", "shield", "inventory", "image", "z"
}
```
It will be placed in the group, because it has all the required `x, y, z` components.

From here, we can iterate over all the entities in a group:

```lua
for i, ent in ipairs(my_group) do
    print("position entity: ", ent.x, ent.y, ent.z)
end

-- This also works:
for i=1, #my_group do
    local ent = my_group[i] 
    print("position entity: ", ent.x, ent.y, ent.z)
end

```

We can also get the size of a group:
```lua

print(my_group:size() == #my_group) -- prints `true`


```



------------------------------------------------

## Callbacks:

```lua

my_group:onAdded(function(ent)
    -- Callback, for whenever `ent` is added to the group
end)

my_group:onRemoved(function(ent)
    -- Callback, for whenever `ent` is removed from the group
end)


```


