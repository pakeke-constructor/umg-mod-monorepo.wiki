
# Mod wiki

@game@ uses an Entity Component System called [cy](https://github.com/pakeke-constructor/cy).

In @game@, there is a server-side and a client-side.

The server-side should be responsible for the game logic, and should be trusted
with the game-state.

The client-side is responsible for rendering special effects, playing sounds,
receiving player input, etc.


-------------------------------------------------

Every game object in @game@ is an [entity](https://github.com/pakeke-constructor/mod-testing/files/8794745/entity.md).
Think of an entity as a glorified lua table. 

The components of an entity will determine what [group](https://github.com/pakeke-constructor/mod-testing/files/8794744/group.md) it belongs to.






