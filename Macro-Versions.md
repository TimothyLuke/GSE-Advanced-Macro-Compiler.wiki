GS-E allows you to store multiple version of a macro with the intent that you can make an edit and then review that and tweak it a bit more.  The idea was that you looked at version 1 and then made an edit and it makes version 2.  After that you make another edit and it makes Version 3.  Version 3 doesnt quite work as well so you want to go back to version 2 you can.  Modifing the mod to enable this to work has created a knock on effect.  If you edit both in the game and via a mod like GS-myMacros you need to understand how versioning works.

When GS-E loads it looks for any GS-* addons and then loads them in.  The order is variable and determined by how Blizzard feels at the time.  As it processes the sequences it checks if the sequence already exists. If not that version becomes version 1.  If another sequence loads in with the same name it will become version 2 and so on.  If two mods both want to load version 2, it will say there is a conflict and make one version 3.  After all the addons have loaded it then loads the macros you have created or edited in game.

How this practically looks is like this - lets use a macro named DB_Ret that is present both ingame and in GS-DraikMacros

> GS-DraikMacros becomes version 1
> my ingame edit becomes version 2

Now if i save a version in GS-myMacros this wont be loaded until the next time we do a complete reload.  For some reason in the reload myMacros is loaded before DraikMacros so you get

> GS-myMacros becomes version 1  (This is supposed to be our latest version)
> GS-DraikMacros becomes version 2
> my ingame edit becomes version 3

# Tips to resolving this

## Only Edit in one source
Choose to edit either in game or via a myMacros mod.  Dont try to do both unless you understand version management

## Set a version number for your latest version.
add a version=100000, tag to your macro.  Again this is not advised.  Your best advice is to edit via one method.

## Ingame set an active version
* type /gsse 
* Select your Macro
* press Manage Versions
This will create a split screen with your active version at the top and a drop down list to select versions from at the bottom.  YOu can coose an alternate version and choose to either delete or make that version active.  You can only delete versions you have made in game as every time you load back in the other mod macros will always reload.
