# If statements
**************************************

An if statement checks to see if something is true before running a function.
In this example, we'll continue our shushing plugin to only shush certain players.

## Only shush people you don't like

Change the code you added last time to the following:
************************

function onPlayerChat(args){
	if(args.player == "annoying player's name here"){
		killPlayer(args.player);
	}
}

mkHook("playerChat", "onPlayerChat");

************************

Replace "annoying person's name here" with an annoying player's name. (Or to test it, yours.)
Basically this says "If the name of the player who sent the message is the name of an annoying person, kill them".