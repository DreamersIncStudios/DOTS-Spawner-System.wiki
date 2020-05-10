Features to be Added.
* World NPC spawning System System to create and maintain a set number of NPC in scene at a given time. 
  * NPC will respawn after an set amount of time 
* Redesign Wave Spawn system
  * Each enemy that can be spawn in a level wave will be have a Wave Spawner Entity in the scene. The Wave Spawner Entity contain a component with data regard the Enemy Base Stats and Level Mod and DynamicBuffer detailing Wave specific spawning information. 
* Add level scaling enemy loot drop system
  * Enemies get access to better loot as they increase in level. 
    * This maybe be move to another rev.
  * Refactor and Improved Loot Drop System performance. 



This system will tie into DOTS IAUS project in preparing for inclusion in game 

There will be 2 systems one regular/City NPC and one for Enemy/Combat/Interact-able NPCS  