
### Basic info: 
@game@ uses an Entity Component System called [cy](https://github.com/pakeke-constructor/cy).

In @game@, there is a server-side and a client-side.<br>
The server-side should be responsible for the game logic, and should be trusted
with the game-state.<br>
The client-side is responsible for rendering special effects, playing sounds,
receiving player input, etc.

Every game object in @game@ is an [entity](entity).
Think of an entity as a glorified lua table. 

The components of an entity will determine what [group](group) it belongs to.


### API reference:
There are two API references, one for server side, and one for client side:<br>
- [Server side API](Server side Mod API)<br>
- [Client side API](Client side Mod API)<br>



