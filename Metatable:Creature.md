The Creature metatable contains all of the methods that handle/require creatures.  
This metatable is also <u>inherited</u> by the [[Player|Metatable:Player]], [[Monster|Metatable:Monster]] and [[Npc|Metatable:Npc]] metatables, therefore they can use these Creature methods.  

Creating an instance of the Creature metatable (2 options):
```Lua
local creature = Creature(uid)
local creature = Creature(name)
```
		
###Available methods:
[addCondition()](#addCondition)  
[addHealth()](#addHealth)  
[addMana()](#addMana)  
[canSee()](#canSee)  
[canSeeCreature()](#canSeeCreature)  
[changeSpeed()](#changeSpeed)  
[getBaseSpeed()](#getBaseSpeed)  
[getCondition()](#getCondition)  
[getDamageMap()](#getDamageMap)  
[getDescription()](#getDescription)  
[getDirection()](#getDirection)  
[getFollowCreature()](#getFollowCreature)  
[getHealth()](#getHealth)  
[getId()](#getId)  
[getLight()](#getLight)  
[getMana()](#getMana)  
[getMaster()](#getMaster)  
[getMaxHealth()](#getMaxHealth)  
[getMaxMana()](#getMaxMana)  
[getName()](#getName)  
[getOutfit()](#getOutfit)  
[getParent()](#getParent)  
[getPathTo()](#getPathTo)  
[getPosition()](#getPosition)  
[getSpeed()](#getSpeed)  
[getSummons()](#getSummons)  
[getTarget()](#getTarget)  
[getTile()](#getTile)  
[isCreature()](#isCreature)  
[isHealthHidden()](#isHealthHidden)  
[isInGhostMode()](#isInGhostMode)  
[isItem()](#isItem)  
[isMonster()](#isMonster)  
[isNpc()](#isNpc)  
[isPlayer()](#isPlayer)  
[isRemoved()](#isRemoved)  
[registerEvent()](#registerEvent)  
[remove()](#remove)  
[removeCondition()](#removeCondition)  
[say()](#say)  
[setDirection()](#setDirection)  
[setDropLoot()](#setDropLoot)  
[setFollowCreature()](#setFollowCreature)  
[setHiddenHealth()](#setHiddenHealth)  
[setLight()](#setLight)  
[setMaster()](#setMaster)  
[setMaxHealth()](#setMaxHealth)  
[setOutfit()](#setOutfit)  
[setTarget()](#setTarget)  
[teleportTo()](#teleportTo)  
[unregisterEvent()](#unregisterEvent)  


***

<a name="addCondition"/>
###### addCondition()
```Lua
local creature = Creature(...)
creature:addCondition()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="addHealth"/>
###### addHealth()
```Lua
local creature = Creature(...)
creature:addHealth()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="addMana"/>
###### addMana()
```Lua
local creature = Creature(...)
creature:addMana()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="canSee"/>
###### canSee()
```Lua
local creature = Creature(...)
creature:canSee()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="canSeeCreature"/>
###### canSeeCreature()
```Lua
local creature = Creature(...)
creature:canSeeCreature()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="changeSpeed"/>
###### changeSpeed()
```Lua
local creature = Creature(...)
creature:changeSpeed()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getBaseSpeed"/>
###### getBaseSpeed()
```Lua
local creature = Creature(...)
creature:getBaseSpeed()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getCondition"/>
###### getCondition()
```Lua
local creature = Creature(...)
creature:getCondition()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getDamageMap"/>
###### getDamageMap()
```Lua
local creature = Creature(...)
creature:getDamageMap()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getDescription"/>
###### getDescription()
```Lua
local creature = Creature(...)
creature:getDescription()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getDirection"/>
###### getDirection()
```Lua
local creature = Creature(...)
creature:getDirection()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getFollowCreature"/>
###### getFollowCreature()
```Lua
local creature = Creature(...)
creature:getFollowCreature()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getHealth"/>
###### getHealth()
```Lua
local creature = Creature(...)
creature:getHealth()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getId"/>
###### getId()
```Lua
local creature = Creature(...)
creature:getId()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getLight"/>
###### getLight()
```Lua
local creature = Creature(...)
creature:getLight()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getMana"/>
###### getMana()
```Lua
local creature = Creature(...)
creature:getMana()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getMaster"/>
###### getMaster()
```Lua
local creature = Creature(...)
creature:getMaster()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getMaxHealth"/>
###### getMaxHealth()
```Lua
local creature = Creature(...)
creature:getMaxHealth()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getMaxMana"/>
###### getMaxMana()
```Lua
local creature = Creature(...)
creature:getMaxMana()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getName"/>
###### getName()
```Lua
local creature = Creature(...)
creature:getName()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getOutfit"/>
###### getOutfit()
```Lua
local creature = Creature(...)
creature:getOutfit()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getParent"/>
###### getParent()
```Lua
local creature = Creature(...)
creature:getParent()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getPathTo"/>
###### getPathTo()
```Lua
local creature = Creature(...)
creature:getPathTo()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getPosition"/>
###### getPosition()
```Lua
local creature = Creature(...)
creature:getPosition()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getSpeed"/>
###### getSpeed()
```Lua
local creature = Creature(...)
creature:getSpeed()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getSummons"/>
###### getSummons()
```Lua
local creature = Creature(...)
creature:getSummons()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getTarget"/>
###### getTarget()
```Lua
local creature = Creature(...)
creature:getTarget()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="getTile"/>
###### getTile()
```Lua
local creature = Creature(...)
creature:getTile()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="isCreature"/>
###### isCreature()
```Lua
local creature = Creature(...)
creature:isCreature()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="isHealthHidden"/>
###### isHealthHidden()
```Lua
local creature = Creature(...)
creature:isHealthHidden()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="isInGhostMode"/>
###### isInGhostMode()
```Lua
local creature = Creature(...)
creature:isInGhostMode()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="isItem"/>
###### isItem()
```Lua
local creature = Creature(...)
creature:isItem()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="isMonster"/>
###### isMonster()
```Lua
local creature = Creature(...)
creature:isMonster()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="isNpc"/>
###### isNpc()
```Lua
local creature = Creature(...)
creature:isNpc()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="isPlayer"/>
###### isPlayer()
```Lua
local creature = Creature(...)
creature:isPlayer()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="isRemoved"/>
###### isRemoved()
```Lua
local creature = Creature(...)
creature:isRemoved()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="registerEvent"/>
###### registerEvent()
```Lua
local creature = Creature(...)
creature:registerEvent()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="remove"/>
###### remove()
```Lua
local creature = Creature(...)
creature:remove()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="removeCondition"/>
###### removeCondition()
```Lua
local creature = Creature(...)
creature:removeCondition()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="say"/>
###### say()
```Lua
local creature = Creature(...)
creature:say(text, type[, ghost = false[, target = nullptr[, position]]])
```
> **Description:** Test description  
> **Parameters:** <ul><li>_text_ - _Text shown to others._</li><li>_type_ - _Type of text that is shown._</li><li>_ghost_ - _(optional, default = false)_</li><li>_target_ - _(optional, default = nullptr)_</li><li>_position_ - _(optional)_</li></ul>
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setDirection"/>
###### setDirection()
```Lua
local creature = Creature(...)
creature:setDirection()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setDropLoot"/>
###### setDropLoot()
```Lua
local creature = Creature(...)
creature:setDropLoot()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setFollowCreature"/>
###### setFollowCreature()
```Lua
local creature = Creature(...)
creature:setFollowCreature()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setHiddenHealth"/>
###### setHiddenHealth()
```Lua
local creature = Creature(...)
creature:setHiddenHealth()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setLight"/>
###### setLight()
```Lua
local creature = Creature(...)
creature:setLight()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setMaster"/>
###### setMaster()
```Lua
local creature = Creature(...)
creature:setMaster()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setMaxHealth"/>
###### setMaxHealth()
```Lua
local creature = Creature(...)
creature:setMaxHealth()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setOutfit"/>
###### setOutfit()
```Lua
local creature = Creature(...)
creature:setOutfit()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="setTarget"/>
###### setTarget()
```Lua
local creature = Creature(...)
creature:setTarget()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="teleportTo"/>
###### teleportTo()
```Lua
local creature = Creature(...)
creature:teleportTo()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="unregisterEvent"/>
###### unregisterEvent()
```Lua
local creature = Creature(...)
creature:unregisterEvent()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0