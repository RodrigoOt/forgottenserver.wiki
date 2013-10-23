The scripting interface in The Forgotten Server is supported by the Lua programming language. You can customize the server with scripts for action events (using items), chat channel events (joining, speaking and leaving), creature events (login, logout and death), global events (startup, shutdown, players record, timed, intervals), monster events (artificial intelligence), movements (creature step in/out, moving items), npcs (artificial intelligence), raids, talkactions (speaking in local chat) and weapons.

### Metatables
Lua does not have a class system. However, it is possible to emulate a similar system in Lua, called **Metatables**.

The script interface provides the following metatables:
* [[Metatable: Combat]]
* [[Metatable: Condition]]
* [[Metatable: Container]]
* [[Metatable: Creature]]
* [[Metatable: Group]]
* [[Metatable: Guild]]
* [[Metatable: House]]
* [[Metatable: Item]]
* [[Metatable: ItemType]]
* [[Metatable: ModalWindow]]
* [[Metatable: Monster]]
* [[Metatable: NetworkMessage]]
* [[Metatable: Npc]]
* [[Metatable: Player]]
* [[Metatable: Position]]
* [[Metatable: Town]]
* [[Metatable: Tile]]
* [[Metatable: Vocation]] 