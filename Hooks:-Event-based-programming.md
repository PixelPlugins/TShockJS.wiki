# Adding hooks (events)
****************************************************

Hooks are event the can happen in the game that you link functions to.
After you link a function to a hook, that function will be called when the event happens. (Similar to how commands work.)
In the example we will use the playerChat hook to kill a player when they send a chat message.

## Making people be quite

Add the following code to your plugin to make players shush:
*************************************

function onPlayerChat(args){
	killPlayer(args.player);
}

mkHook("playerChat", "onPlayerChat");

*************************************

The mkHook function links a function to a hook.
The first parameter is the type of hook. (String)
The second parameter is the name of the function to be called when that hook occurs. (String)