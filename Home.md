Welcome to the DOTS-Spawner-System wiki!
## Purpose

The intent of the project is create a spawning system that call be used in Upcoming game project code named Project Rebirth. The objects for the project are as follows
* Create a single spawning system that can be used everywhere in the project. 
* Ability to spawn all GameObject types. IE Player Character, Enemy Characters, Loot, Items etc etc....
* Utilize a Hybrid ECS Structure. While DOTS is the future, a lot of Unity is still dependent on Monobehaviours. Also replace existing system to work this system is outside of the scope at this time. 

## Approach

The initial approach is a ScriptableObject and Databases. All spawn objects will be ScriptableObjecs stored in a databases. The spawner system will access the data by looking up a Spawn ID. 