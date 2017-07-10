# Making your first plugin
(Please read the readme if you haven't already to see how to load plugins!)

In the jsplugins folder, create a new file called myfirstplugin.js and open it with your favorite text/code editor.
I assume you already know javascript or basic coding syntax, so I will not be explaining the fine details of the code below.

In the file write the following code:
*****************************************

mkCmd("sayhi", "onSayHiCommandRun");

function onSayHiCommandRun(args){
    tellPlayer(args.player, "Hello!");
}

*****************************************