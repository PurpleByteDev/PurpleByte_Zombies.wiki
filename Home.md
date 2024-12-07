# Welcome to the PurpleByte_Zombies wiki!

you can buy it from here: https://purplebyte.tebex.io/PBZ

this wiki will explain how to install, use and modify the PurpleByte Zombies script.

## how it works:
the script will listen for a population create event and request the server to create a zombie at that location. then will cancel the normal population ped.

the script can allow for animals to spawn normally or also block.

the script will only create a configurable maximum of zombies around a player / area

You can also increase the culling area for the zombies when no player is around

you can change the zombie models, animations, attack animations, damage numbers, sound ranges, looking ranges, attack ranges and other things

you can call a server command to create a horde at a location

you can add safe zones (location + radius). zombies will not spawn at safe zones but can be lured

## PurpleByte Zombies can:
### hear players:
* sneaking
* run sneaking
* walking
* running
* sprinting
* jumping

### see players:
* see player at a configurable angle and distance (default is 90 angle and ~25 meters)
* see player inside a vehicle
* zombie will not see player behind cover or walls, zombie can check for multiple points of a player ped to check if can be seen (default is head and torso)

### misc 
* go towards explosion sounds (can configure the radius per explosion and a default)
* go towards running vehicles (can configure for each vehicle radius and a default if vehicle is not found)

### attack players:
* zombies will attack a player if inside range and angle
* zombies can trip players if sucessful attack (default 10% chance, 0% never trips 100% always trips)
* zombies will attack when on the ground trying to get up (they will look like they are sitting, they wont attack if ragdolling)
* zombies will attack player inside vehicle if door is open or in a seat that should be able to be attacked (bikes, sideways in a buzzard etc)

