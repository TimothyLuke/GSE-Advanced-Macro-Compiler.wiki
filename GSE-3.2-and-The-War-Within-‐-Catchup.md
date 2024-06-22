# Preamble
Up until The War Within, Mods like GSE were able to use the MacroText attribute on WoW's [SecureActionButtonTemplate](https://warcraft.wiki.gg/wiki/SecureActionButtonTemplate).  This ability was removed with the War Within Alpha.  What this means for mods is that they no longer can execute macro commands. With the remaining capabilities of SecureActionButtonTemplate, GSE can retain its capabilities by using it directly.  GSE now consists of 3 main sections.  Sequences, Variables and Macros.  The menu to these is shown when you hit `/gse`.

# Sequences
The updated Sequences replace the actions of GSE 3.1.  The old sequence viewer/menu has been merged with the editor and you select the Template you want to work on from the left.
* Spell/Item/Macro/Toy/Pet Ability
* Unit Name
* Action Type

![image](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/assets/573717/93331afa-7582-481c-a2ec-b586b21c868e)

## Action Type
The action type determines what type of thing SecureActionButtonTemplate will do on this click.  
* Pet Ability is for Pet skills like Claw 
* Toy for a Toybox Item 
* Macro to call another macro that exists in /macro
* Item to use an item
* Spell to use a spell

## Unit Name
The Unit Name is the target a spell can be cast on.  This is mostly synonymous with the @ mods used in macro commands.  player for example = [@player], focus for [@focus].  The values that can be used here are defined [https://warcraft.wiki.gg/wiki/UnitId](https://warcraft.wiki.gg/wiki/UnitId)

### #cursor workaround.
Now @cursor does not have a replacement that can be used in this case.  To work around this you need to create an ordinary macro and change the Action type to Macro. This isn't ideal, and I am tracking how this progresses in https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/issues/1436

![image](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/assets/573717/dcb40a98-d1aa-476c-837a-057fe9c05a90)

## Spell/Item/Macro/Toy/Pet Ability
The thing you actually want to do.  In the case of spells these are stored as their ID to allow for translation between languages.  For items, these can be the item name or the [https://warcraft.wiki.gg/wiki/Equipment_slot](Paperdoll Slot).  In the future, items might also store their ID to allow for translation between languages.

# Variables
Variables are chunks of Lua programming code that return either a string or a boolean.  

![image](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/assets/573717/8f6c6ae8-43ac-4487-ad79-0119f9f9c52c)

Boolean functions allow the ability to do If blocks in the editor, while String variables can be referenced in Sequences by putting the Implementation Link into the sequence Spell or Unit box.  

![image](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/assets/573717/4acbd234-d3e4-4104-b9ba-3d532bcf3605)

Further information on Variables is located [here](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/wiki/Useful-Variables)

# Macros
Macros now all have to be located in /macro.  In previous versions of GSE, you used variables like KeyPress and KeyRelease to go before and after the content of the action.  These now all have to be included in the actual macro located in /macro itself.  The bad news is you have to be efficient.  A max of 255 characters can be in this /macro.  

![image](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/assets/573717/3ff25ed6-bc19-45d1-8c7e-11ea2b38b33a)

To call a GSE Sequence you need a `/click` line in the macro.  The format of this command is still dependent on the CVar [ActionButtonKeyDown](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/wiki/ActionButtonKeyDown-or-ActionButtonKeyUp-and-Why-this-matters---Macro-Cycling-not-firing).  This /click command can use mods so things like `/click [nochanneling] GSESEQUENCE` is both possible and practical.  It is recommended to swap to KeyUp as opposed to KeyDown as the extra characters for KeyDown chew up valuable characters.

If the macro name is the same as the GSE Sequence, GSE can update the icon as you use the sequence.  You can also create a stub sequence by right clicking on the Sequence in the Editor

![image](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/assets/573717/495b68ff-7158-4c5f-be48-fdba2f4a8265)

Note: By the time TWW enters prepatch it is hoped that a macro manager component will be included in GSE.
