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
## How it works

The mkCmd command (note the capital C) creates a chat command.
A chat command is something you type in the chat with a / before it to do something.
In this example we create a command called sayhi, so that whenever someone types /sayhi in the chat, it will do something.
How do we know what it will do? Well, the second parameter in mkCmd tells what will happen when the command is run.
This parameter is a string, the name of the function that should be run when the command is typed.
In this case, we have defined a function called onSayHiCommandRun, and the name of the function is passed into mkCmd.
When mkCmd calls the function when the command is typed, it passes a parameter called args.
Args contains information about the call like the player who typed the command.
We use the function tellPlayer to say "Hello!" to the player who typed the command by running tellPlayer(args.player, "Hello");.

