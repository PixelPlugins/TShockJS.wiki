# Other hook types
*****************************

There are more types of hooks than just "playerChat".
In this example, we don't let any mobs spawn by killing them right after they spawn.

## Making the world less evil

Add the following code to your plugin to keep mobs from spawning:

****************************

function onMobSpawn(args){
	killNpc(args.npc);
}

mkHook("npcSpawn", "onMobSpawn");

****************************

The npcSpawn hook is fired every time a mob/living thing (npc) spawns.
The killNpc function kills the mob/living thing (npc) that is passed as a parameter.