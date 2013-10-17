=====================
#### Engine
* Rework damage messages to group elemental damages as secondary in the same damage packet

#### Scripting interface
* New Lua functions in Creature metatable:
 * isGhost(), returns a boolean if the creature is in ghost mode
* New Lua functions in Player metatable:
 * setStamina(new_value), updates the players stamina and sends the change to the client
