**THIS PAGE IS OUT OF DATE AND IN THE PROCESS OF BEING UPDATED**

A sequence is broken down into 5 elements.

1. Metadata
    * Title
    * SpecID
    * Author
    * helpTxt
    * icon
    * version
    * source
    * authorversion

2. StepFunction

3. PreMacro

4. Sequence

5. PostMacro

Of these The Title in the Metadata and the Sequence are mandatory.  Everything else is optional but you will achieve higher functionality by using it.

## Metadata
### Title - Mandatory
This is specified in the declaration of the sequence.  
`Sequences['DB_Mmtest'] = {
  ...
  }`
This forms the frame of the sequence
### SpecID
The SpecID is a numeric value that represents each specialisation for a class.  FOr example Paladins have Retribution (70), Holy (65) and Protection (66)

Each of these are defined at http://wowprogramming.com/docs/api_types#specID

You can view your current specID by entering 
`/gs showspec`

### Author
The author of the Sequence.

    `author="Draik@Nagrand"`

### helpTxt
This is a field that is used to store notes about a macro.  If using the Sequence Editor, this will be prepopulated with the talents you are currently using.  If you haven't selected a talent at a tier it will report a '?' for that row.

`helpTxt = "Talents 1,2,3,1,2,3,1"`
  
`helpTxt = "This macro does stuff.  Useful talents for this macro would be 1231231"`

### icon
This allows you to specify an icon for the macro when it is automatically created in the Macro tab

`icon='Ability_Hunter_FocusedAim'`

If you wish to have the icon update to the current spell, use 
`icon="INV_MISC_QUESTIONMARK"`

### version
This is the internal version number of the macro.  This is unique to the character.  If two mods load a sequence with the same name this will trigger a collision.  The second macro will be loaded as version +1.  You can use the Sequence Editor to review which version you wish to remain as the active version. This will automatically be set by the mod. 

### source
This will show where the macro came from.  Those from addons like GS-DraikMacros will show that as the source.  Any locally created macros will show "Local" as the source.  Local macros can be deleted via the editor.  Non local macros cannot as they will be reloaded from their source mod next time the user logs in.  This will automatically be set by the mod.

### authorversion
This is the version number of the mod that the macro came from.  Local macros will not have an authorversion. This will automatically be set by the mod.

## StepFunction
The StepFunction describes how a sequence is iterated through.  The standard StepFunction iterates through a sequence line by line and then returns to the first line.  Not describing a StepFunction produces these actions.

An example of an advanced StepFunciton looks like
`StepFunction = [[`
 
  `stepa = "481121114611138312115911116"`
  
  `limit = string.len(stepa) or 1`
  
  `if stepc == nil then`
  
    `stepc = 1`
  
  `end`
  
  `if stepc >= limit then`
  
    `stepc = 1`
  
  `else`
  
    `stepc = stepc + 1`
  
  `end`
  
  `step = tonumber(strsub (stepa, stepc, stepc))`
  
  `]],`

### GSStaticPriority
This is a special predefined StepFuntion that is used for Priority lists.  For example you have 4 abilities with the first being the highest priority and the last being the lowest priority.

    `StepFunction = GSStaticPriority,`

in a sequence this overides the sequential behaviour that is standard in GS-E and prevents having to write

`StepFunction = [[`
  
`limit = limit or 1`
  
`if step == limit then`
  
`limit = limit % #macros + 1`
  
`step = 1`
  
`else`
  
`step = step % #macros + 1`
  
`end`
  
`]],`
  
in each sequence.

This works like the following
Suppose you had a sequence with the following three items:
* Cast 1 – 5 sec cooldown
* Cast 2 – 10 sec cooldown
* Cast 3 – 2 sec cooldown

Without a step function it will cycle Cast 1, Cast 2, Cast 3 and then back to Cast 1. If something is on cooldown it will just skip to the next spell.

With that step function it will try Cast 1 first. Then It will try Cast 1 and if that is on cooldown go to Cast 2. Next it will Try Cast 1 and if it is on cooldown, Cast 2 and if that is on cooldown cast 3.

Using the GSStaticPriority StepFunction you would get in real terms something like 123313323 but cast 1 would have the highest priority then cast 2.

## PreMacro
The PreMacro is a series of steps that are executed each key press.

`PreMacro = [[`
  
`/targetenemy [noharm][dead]`
  
`/petautocastoff [group] Growl`
  
`/petautocaston [nogroup] growl`
  
`]],`

## Sequence - Mandatory
This is the series of steps that are executed.  One click = 1 line of execution.  The StepFunction will determine the next line.  There must be at least one line in this area.

`"/castsequence Multi-Shot,Kill Command",`
  
`"/cast !Chimaera Shot",`
  
`"/cast !Dire Beast",`
  
`"/cast Cobra Shot",`
  
`"/cast Bestial Wrath",`
  
`"/cast Titan's Thunder",`
  
`"/cast A Murder of Crows",`
  

What makes this powerful is that any in game command can be executed here.  For example you could have a line that outputs information to the player like:
    '/run print("Hellow World!")',

## PostMacro
Similar to the PreMacro this runs after each keyclick.  It is common to put burst cooldowns and item uses like trinkets into this place.
`PostMacro = [[`
  
    `/startattack`
  
    `/use [combat]13`
  
    `/use [combat]14`
  
    `]],`
  
    `}`
  
From that example 11 and 12 are Rings, 13 and 14 Trinkets.

# Putting it all together
`    Sequences['DB_Ret'] = {`
  
    `specID = 70,`
  
    `author = "Draik",`
  
    `helpTxt = "Retribution Single Target macro - 3311112.",`
  
    `icon = "INV_Sword_2H_AshbringerCorrupt",`
  
    `PreMacro = [[`
  
    `/targetenemy [noharm][dead]`
  
    `]],`
  
    `'/cast Judgment',`
  
    `'/cast Crusader Strike',`
  
    `'/cast Blade of Justice',`
  
    `'/cast [combat]!Consecration',`
  
    `'/cast [combat]!Crusade',`
  
    `'/cast !Wake of Ashes',`
  
    `"/cast Templar's Verdict",`
  
    `PostMacro = [[`
  
    `/use [combat]13`
  
    `/use [combat]14`
  
    `]],`
  
    `}`