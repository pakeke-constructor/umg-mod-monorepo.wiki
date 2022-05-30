
# Entities

-------------------------------------------

Entities are the "Game-Objects" of @game@; pretty much everything is an entity.

**Think of an entity as like a glorified lua table.**

---------------------------------------

Entities can only be created on server-side.

When an entity is created, it is automatically sent over to client-side on the next frame.

---------------------------------------

Entities are stored in [groups](group.md).


----------------------------------------------------

## Defining entities:

All entities are defined inside the `entities` folder.

Each entity definition is a lua file, that returns an "entity definition" table.
Example:
```lua
return {    
    image = "player_1.png",
    color = {1,1,0},
    
    "health",
    "x", "y"
}
```
This entity has the following components:
`x`, `y`, `health`, `color`, and `image`.

## Shared components:

Whats unique is the concept of "Shared components".

In the above example, `x`, `y`, and `health` are **regular components**,
and `image` and `color` are **shared components.**

Think of shared components as like a static class variable in Java; 
it's just a regular component that is shared between all instances of 
that entity-type.

This allows us to save a lot of memory, as each entity only stores it's
**regular components.**

----------------------------------------------------------------------

Note that [groups](group.md) do not care whether a component is shared or not.

These entities will be put in all the same groups:
```lua
{ "x", "y", "z" }
and
{ x=10, y=-5, z=15 }
```




