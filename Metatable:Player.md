The Player metatable contains all of the methods that handle/requrie players.  

Creating an instance of the Player metatable (2 options):
```Lua
local player = Player(uid)
local player = Player(name or wildcard)
```
###Available methods:
[addBlessing()](#addBlessing)  
[addExperience()](#addExperience)  
[addItem()](#addItem)  
[addItemEx()](#addItemEx)  
[addManaSpent()](#addManaSpent)  
[addMapMark()](#addMapMark)  
[addMoney()](#addMoney)  
[addMount()](#addMount)  
[addOutfit()](#addOutfit)  
[addOutfitAddon()](#addOutfitAddon)  
[addPremiumDays()](#addPremiumDays)  
[addSkillTries()](#addSkillTries)  
[addSoul()](#addSoul)  
[canLearnSpell()](#canLearnSpell)  
[channelSay()](#channelSay)  
[forgetSpell()](#forgetSpell)  
[getAccountId()](#getAccountId)  
[getAccountType()](#getAccountType)  
[getBankBalance()](#getBankBalance)  
[getBaseMagicLevel()](#getBaseMagicLevel)  
[getCapacity()](#getCapacity)  
[getClient()](#getClient)  
[getContainerById()](#getContainerById)  
[getContainerId()](#getContainerId)  
[getContainerIndex()](#getContainerIndex)  
[getDeathPenalty()](#getDeathPenalty)  
[getDepotChest()](#getDepotChest)  
[getEffectiveSkillLevel()](#getEffectiveSkillLevel)  
[getExperience()](#getExperience)  
[getFreeCapacity()](#getFreeCapacity)  
[getGroup()](#getGroup)  
[getGuid()](#getGuid)  
[getGuild()](#getGuild)  
[getGuildLevel()](#getGuildLevel)  
[getGuildNick()](#getGuildNick)  
[getHouse()](#getHouse)  
[getInbox()](#getInbox)  
[getIp()](#getIp)  
[getItemById()](#getItemById)  
[getItemCount()](#getItemCount)  
[getLastLoginSaved()](#getLastLoginSaved)  
[getLevel()](#getLevel)  
[getMagicLevel()](#getMagicLevel)  
[getManaSpent()](#getManaSpent)  
[getMaxSoul()](#getMaxSoul)  
[getMoney()](#getMoney)  
[getParty()](#getParty)  
[getPremiumDays()](#getPremiumDays)  
[getSex()](#getSex)  
[getSkillLevel()](#getSkillLevel)  
[getSkillPercent()](#getSkillPercent)  
[getSkillTries()](#getSkillTries)  
[getSkull()](#getSkull)  
[getSkullTime()](#getSkullTime)  
[getSlotItem()](#getSlotItem)  
[getSoul()](#getSoul)  
[getStamina()](#getStamina)  
[getStorageValue()](#getStorageValue)  
[getTown()](#getTown)  
[getVocation()](#getVocation)  
[hasBlessing()](#hasBlessing)  
[hasLearnedSpell()](#hasLearnedSpell)  
[hasMount()](#hasMount)  
[hasOutfit()](#hasOutfit)  
[isPlayer()](#isPlayer)  
[isPzLocked()](#isPzLocked)  
[learnSpell()](#learnSpell)  
[openChannel()](#openChannel)  
[popupFYI()](#popupFYI)  
[removeBlessing()](#removeBlessing)  
[removeExperience()](#removeExperience)  
[removeItem()](#removeItem)  
[removeMoney()](#removeMoney)  
[removeMount()](#removeMount)  
[removeOutfit()](#removeOutfit)  
[removeOutfitAddon()](#removeOutfitAddon)  
[removePremiumDays()](#removePremiumDays)  
[save()](#save)  
[sendChannelMessage()](#sendChannelMessage)  
[sendOutfitWindow()](#sendOutfitWindow)  
[sendPrivateMessage()](#sendPrivateMessage)  
[sendTextMessage()](#sendTextMessage)  
[sendTutorial()](#sendTutorial)  
[setAccountType()](#setAccountType)  
[setBankBalance()](#setBankBalance)  
[setCapacity()](#setCapacity)  
[setGhostMode()](#setGhostMode)  
[setGroup()](#setGroup)  
[setGuild()](#setGuild)  
[setGuildLevel()](#setGuildLevel)  
[setGuildNick()](#setGuildNick)  
[setMaxMana()](#setMaxMana)  
[setSex()](#setSex)  
[setSkull()](#setSkull)  
[setSkullTime()](#setSkullTime)  
[setStamina()](#setStamina)  
[setStorageValue()](#setStorageValue)  
[setTown()](#setTown)  
[setVocation()](#setVocation)  
[showTextDialog()](#showTextDialog)  


***

<a name="addBlessing"/>
###### addBlessing()
```Lua
local player = Player(...)
player:addBlessing()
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

<a name="addExperience"/>
###### addExperience()
```Lua
local player = Player(...)
player:addExperience()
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

<a name="addItem"/>
###### addItem()
```Lua
local player = Player(...)
player:addItem(itemId[, count = 1[, canDropOnMap = true[, subType = 1[, slot = CONST_SLOT_WHEREEVER]]]])
```
> **Description:** This function gives the player a newly created item.  
> **Parameters:** <ul><li>_itemId_ - _Type of item created._</li><li>_count_ - _How many items that are created. (optional, default = 1)_</li><li>_canDropOnMap_ - _Drops any remaining items on the map. (optional, default = true)_</li><li>_subType_ - _Subtype the item(s) should have. (optional, default = 1)_</li><li>_slot_ - _Slot the item should be assigned to. (optional, default = CONST_SLOT_WHEREEVER)_</li></ul>
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0

***

<a name="addItemEx"/>
###### addItemEx()
```Lua
local player = Player(...)
player:addItemEx()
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

<a name="addManaSpent"/>
###### addManaSpent()
```Lua
local player = Player(...)
player:addManaSpent()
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

<a name="addMapMark"/>
###### addMapMark()
```Lua
local player = Player(...)
player:addMapMark()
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

<a name="addMoney"/>
###### addMoney()
```Lua
local player = Player(...)
player:addMoney()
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

<a name="addMount"/>
###### addMount()
```Lua
local player = Player(...)
player:addMount()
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

<a name="addOutfit"/>
###### addOutfit()
```Lua
local player = Player(...)
player:addOutfit()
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

<a name="addOutfitAddon"/>
###### addOutfitAddon()
```Lua
local player = Player(...)
player:addOutfitAddon()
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

<a name="addPremiumDays"/>
###### addPremiumDays()
```Lua
local player = Player(...)
player:addPremiumDays()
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

<a name="addSkillTries"/>
###### addSkillTries()
```Lua
local player = Player(...)
player:addSkillTries()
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

<a name="addSoul"/>
###### addSoul()
```Lua
local player = Player(...)
player:addSoul()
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

<a name="canLearnSpell"/>
###### canLearnSpell()
```Lua
local player = Player(...)
player:canLearnSpell()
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

<a name="channelSay"/>
###### channelSay()
```Lua
local player = Player(...)
player:channelSay()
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

<a name="forgetSpell"/>
###### forgetSpell()
```Lua
local player = Player(...)
player:forgetSpell()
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

<a name="getAccountId"/>
###### getAccountId()
```Lua
local player = Player(...)
player:getAccountId()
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

<a name="getAccountType"/>
###### getAccountType()
```Lua
local player = Player(...)
player:getAccountType()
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

<a name="getBankBalance"/>
###### getBankBalance()
```Lua
local player = Player(...)
player:getBankBalance()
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

<a name="getBaseMagicLevel"/>
###### getBaseMagicLevel()
```Lua
local player = Player(...)
player:getBaseMagicLevel()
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

<a name="getCapacity"/>
###### getCapacity()
```Lua
local player = Player(...)
player:getCapacity()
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

<a name="getClient"/>
###### getClient()
```Lua
local player = Player(...)
player:getClient()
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

<a name="getContainerById"/>
###### getContainerById()
```Lua
local player = Player(...)
player:getContainerById()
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

<a name="getContainerId"/>
###### getContainerId()
```Lua
local player = Player(...)
player:getContainerId()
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

<a name="getContainerIndex"/>
###### getContainerIndex()
```Lua
local player = Player(...)
player:getContainerIndex()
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

<a name="getDeathPenalty"/>
###### getDeathPenalty()
```Lua
local player = Player(...)
player:getDeathPenalty()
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

<a name="getDepotChest"/>
###### getDepotChest()
```Lua
local player = Player(...)
player:getDepotChest()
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

<a name="getEffectiveSkillLevel"/>
###### getEffectiveSkillLevel()
```Lua
local player = Player(...)
player:getEffectiveSkillLevel()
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

<a name="getExperience"/>
###### getExperience()
```Lua
local player = Player(...)
player:getExperience()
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

<a name="getFreeCapacity"/>
###### getFreeCapacity()
```Lua
local player = Player(...)
player:getFreeCapacity()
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

<a name="getGroup"/>
###### getGroup()
```Lua
local player = Player(...)
player:getGroup()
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

<a name="getGuid"/>
###### getGuid()
```Lua
local player = Player(...)
player:getGuid()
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

<a name="getGuild"/>
###### getGuild()
```Lua
local player = Player(...)
player:getGuild()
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

<a name="getGuildLevel"/>
###### getGuildLevel()
```Lua
local player = Player(...)
player:getGuildLevel()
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

<a name="getGuildNick"/>
###### getGuildNick()
```Lua
local player = Player(...)
player:getGuildNick()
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

<a name="getHouse"/>
###### getHouse()
```Lua
local player = Player(...)
player:getHouse()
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

<a name="getInbox"/>
###### getInbox()
```Lua
local player = Player(...)
player:getInbox()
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

<a name="getIp"/>
###### getIp()
```Lua
local player = Player(...)
player:getIp()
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

<a name="getItemById"/>
###### getItemById()
```Lua
local player = Player(...)
player:getItemById()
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

<a name="getItemCount"/>
###### getItemCount()
```Lua
local player = Player(...)
player:getItemCount()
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

<a name="getLastLoginSaved"/>
###### getLastLoginSaved()
```Lua
local player = Player(...)
player:getLastLoginSaved()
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

<a name="getLevel"/>
###### getLevel()
```Lua
local player = Player(...)
player:getLevel()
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

<a name="getMagicLevel"/>
###### getMagicLevel()
```Lua
local player = Player(...)
player:getMagicLevel()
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

<a name="getManaSpent"/>
###### getManaSpent()
```Lua
local player = Player(...)
player:getManaSpent()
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

<a name="getMaxSoul"/>
###### getMaxSoul()
```Lua
local player = Player(...)
player:getMaxSoul()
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

<a name="getMoney"/>
###### getMoney()
```Lua
local player = Player(...)
player:getMoney()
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

<a name="getParty"/>
###### getParty()
```Lua
local player = Player(...)
player:getParty()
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

<a name="getPremiumDays"/>
###### getPremiumDays()
```Lua
local player = Player(...)
player:getPremiumDays()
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

<a name="getSex"/>
###### getSex()
```Lua
local player = Player(...)
player:getSex()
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

<a name="getSkillLevel"/>
###### getSkillLevel()
```Lua
local player = Player(...)
player:getSkillLevel()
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

<a name="getSkillPercent"/>
###### getSkillPercent()
```Lua
local player = Player(...)
player:getSkillPercent()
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

<a name="getSkillTries"/>
###### getSkillTries()
```Lua
local player = Player(...)
player:getSkillTries()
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

<a name="getSkull"/>
###### getSkull()
```Lua
local player = Player(...)
player:getSkull()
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

<a name="getSkullTime"/>
###### getSkullTime()
```Lua
local player = Player(...)
player:getSkullTime()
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

<a name="getSlotItem"/>
###### getSlotItem()
```Lua
local player = Player(...)
player:getSlotItem()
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

<a name="getSoul"/>
###### getSoul()
```Lua
local player = Player(...)
player:getSoul()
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

<a name="getStamina"/>
###### getStamina()
```Lua
local player = Player(...)
player:getStamina()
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

<a name="getStorageValue"/>
###### getStorageValue()
```Lua
local player = Player(...)
player:getStorageValue()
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

<a name="getTown"/>
###### getTown()
```Lua
local player = Player(...)
player:getTown()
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

<a name="getVocation"/>
###### getVocation()
```Lua
local player = Player(...)
player:getVocation()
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

<a name="hasBlessing"/>
###### hasBlessing()
```Lua
local player = Player(...)
player:hasBlessing()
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

<a name="hasLearnedSpell"/>
###### hasLearnedSpell()
```Lua
local player = Player(...)
player:hasLearnedSpell()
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

<a name="hasMount"/>
###### hasMount()
```Lua
local player = Player(...)
player:hasMount()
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

<a name="hasOutfit"/>
###### hasOutfit()
```Lua
local player = Player(...)
player:hasOutfit()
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
local player = Player(...)
player:isPlayer()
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

<a name="isPzLocked"/>
###### isPzLocked()
```Lua
local player = Player(...)
player:isPzLocked()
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

<a name="learnSpell"/>
###### learnSpell()
```Lua
local player = Player(...)
player:learnSpell()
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

<a name="openChannel"/>
###### openChannel()
```Lua
local player = Player(...)
player:openChannel()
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

<a name="popupFYI"/>
###### popupFYI()
```Lua
local player = Player(...)
player:popupFYI()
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

<a name="removeBlessing"/>
###### removeBlessing()
```Lua
local player = Player(...)
player:removeBlessing()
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

<a name="removeExperience"/>
###### removeExperience()
```Lua
local player = Player(...)
player:removeExperience()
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

<a name="removeItem"/>
###### removeItem()
```Lua
local player = Player(...)
player:removeItem()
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

<a name="removeMoney"/>
###### removeMoney()
```Lua
local player = Player(...)
player:removeMoney()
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

<a name="removeMount"/>
###### removeMount()
```Lua
local player = Player(...)
player:removeMount()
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

<a name="removeOutfit"/>
###### removeOutfit()
```Lua
local player = Player(...)
player:removeOutfit()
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

<a name="removeOutfitAddon"/>
###### removeOutfitAddon()
```Lua
local player = Player(...)
player:removeOutfitAddon()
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

<a name="removePremiumDays"/>
###### removePremiumDays()
```Lua
local player = Player(...)
player:removePremiumDays()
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

<a name="save"/>
###### save()
```Lua
local player = Player(...)
player:save()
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

<a name="sendChannelMessage"/>
###### sendChannelMessage()
```Lua
local player = Player(...)
player:sendChannelMessage()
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

<a name="sendOutfitWindow"/>
###### sendOutfitWindow()
```Lua
local player = Player(...)
player:sendOutfitWindow()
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

<a name="sendPrivateMessage"/>
###### sendPrivateMessage()
```Lua
local player = Player(...)
player:sendPrivateMessage()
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

<a name="sendTextMessage"/>
###### sendTextMessage()
```Lua
local player = Player(...)
player:sendTextMessage()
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

<a name="sendTutorial"/>
###### sendTutorial()
```Lua
local player = Player(...)
player:sendTutorial()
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

<a name="setAccountType"/>
###### setAccountType()
```Lua
local player = Player(...)
player:setAccountType()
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

<a name="setBankBalance"/>
###### setBankBalance()
```Lua
local player = Player(...)
player:setBankBalance()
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

<a name="setCapacity"/>
###### setCapacity()
```Lua
local player = Player(...)
player:setCapacity()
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

<a name="setGhostMode"/>
###### setGhostMode()
```Lua
local player = Player(...)
player:setGhostMode()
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

<a name="setGroup"/>
###### setGroup()
```Lua
local player = Player(...)
player:setGroup()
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

<a name="setGuild"/>
###### setGuild()
```Lua
local player = Player(...)
player:setGuild()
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

<a name="setGuildLevel"/>
###### setGuildLevel()
```Lua
local player = Player(...)
player:setGuildLevel()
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

<a name="setGuildNick"/>
###### setGuildNick()
```Lua
local player = Player(...)
player:setGuildNick()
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

<a name="setMaxMana"/>
###### setMaxMana()
```Lua
local player = Player(...)
player:setMaxMana()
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

<a name="setSex"/>
###### setSex()
```Lua
local player = Player(...)
player:setSex()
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

<a name="setSkull"/>
###### setSkull()
```Lua
local player = Player(...)
player:setSkull()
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

<a name="setSkullTime"/>
###### setSkullTime()
```Lua
local player = Player(...)
player:setSkullTime()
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

<a name="setStamina"/>
###### setStamina()
```Lua
local player = Player(...)
player:setStamina()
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

<a name="setStorageValue"/>
###### setStorageValue()
```Lua
local player = Player(...)
player:setStorageValue()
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

<a name="setTown"/>
###### setTown()
```Lua
local player = Player(...)
player:setTown()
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

<a name="setVocation"/>
###### setVocation()
```Lua
local player = Player(...)
player:setVocation()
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

<a name="showTextDialog"/>
###### showTextDialog()
```Lua
local player = Player(...)
player:showTextDialog()
```
> **Description:** N/A  
> **Parameters:** N/A  
> **Returns:** N/A  
> **Example:** 
```Lua
N/A  
```
Added in version: 1.0