A sequence is broken down into 2 main elements.  THe Metadata sets up the macro while the MacroVersions contain the working parts.  You can have multiple versions of a macro and assign different versions to different situations. 

1. Metadata
    * Title
    * SpecID
    * Author
    * Help
    * Helpline
    * Icon
    * Talents
    * Configuration Defaults

2. MacroVersions
    * StepFunction
    * On Use Actions
    * PreMacro
    * KeyPress
    * Sequence
    * KeyRelease
    * PostMacro

## Reference Example

...

Sequences['SAM_RetRef'] = {
  Author="TimothyLuke",
  SpecID=70,
  Icon='INV_MISC_QUESTIONMARK',
  Talents="1112111",
  Helplink="https://wowlazymacros.com/forums/topic/tls-ret-macro/",
  Help="This is a sample macro that just has every option enabled.  Dont use this is a real sense.",
  Default=1,
  Raid=2,
  PVP=3,
  Mythic=4,
  Heroic=1,
  MacroVersions = {
    [1] = {
      StepFunction = "Priority",
      Trinket1=true,
      Trinket2=true,
      KeyPress={
        "/targetenemy [noharm][dead]",
        "/cast Avenging Wrath",
        "/cast Shield of Vengeance",
      },
      "/cast [talent:5/1] Justicar's Vengeance; [talent:5/2]Eye for an Eye",
      "/cast Templar's Verdict",
      "/cast Judgment",
      "/cast Blade of Justice",
      "/cast Wake of Ashes",
      "/cast Crusader Strike",
      KeyRelease={
      },
    },
    [2] = {
      StepFunction = "Priority",
      Target=true,
      Combat=true,
      KeyPress={
        "/targetenemy [noharm][dead]",
      },
      "/cast [talent:5/1] Justicar's Vengeance; [talent:5/2]Eye for an Eye",
      "/cast Templar's Verdict",
      "/cast Judgment",
      "/cast Blade of Justice",
      "/cast Crusader Strike",
    },
    [3] = {
      StepFunction = "Priority",
      Target=true,
      Head=true,
      KeyPress={
        "/targetenemy [noharm][dead]",
        "/cast Avenging Wrath",
        "/cast Shield of Vengeance",
      },
      "/cast [talent:5/1] Justicar's Vengeance; [talent:5/2]Eye for an Eye",
      "/cast Templar's Verdict",
      "/cast Judgment",
      "/cast Blade of Justice",
      "/cast Wake of Ashes",
      "/cast Crusader Strike",
      KeyRelease={
        "/cast Hand of Hindrance",
      },
    },
    [4] = {
      StepFunction = "Sequential",
      LoopLimit=5,
      Trinket1=true,
      Ring1=true,
      KeyPress={
        "/targetenemy [noharm][dead]",
      },
      PreMacro={
        "/cast Avenging Wrath",
        "/cast [talent:5/2]Eye for an Eye",
      },
      "/cast [talent:5/1] Justicar's Vengeance",
      "/cast Templar's Verdict",
      "/cast Judgment",
      "/cast Blade of Justice",
      "/cast Wake of Ashes",
      "/cast Crusader Strike",
      PostMacro={
        "/cast Shield of Vengeance",
      },
      KeyRelease={
      },
    },
  }
}

...

## Metadata
### Title - Mandatory
This is specified in the declaration of the sequence.  
`Sequences['DB_Mmtest'] = {
  ...
  }`
This forms the frame of the sequence
### SpecID
The SpecID is a numeric value that represents each specialisation for a class.  For example Paladins have Retribution (70), Holy (65) and Protection (66) or a class wide id of 2

Each of these are defined at http://wowprogramming.com/docs/api_types#specID

You can view your current specID by entering 
`/gs showspec`

### Author
The author of the Sequence.

    `Author="Draik@Nagrand"`

### Talents
This is a field that is used to store notes about a macro.  If using the Sequence Editor, this will be prepopulated with the talents you are currently using.  If you haven't selected a talent at a tier it will report a '?' for that row.

`Talents = "1,2,3,1,2,3,1"`
`Talents = "1,2,3,1,?,3,1"` 

A ? is used to specify that any talent can be used in this slot and it is up to the user to choose one.
  
### Icon
This allows you to specify an icon for the macro when it is automatically created in the Macro tab

`icon='Ability_Hunter_FocusedAim'`

The default uses the ? icon which will update the icon to the current spell as it is being executed.  
`icon="INV_MISC_QUESTIONMARK"`


## StepFunction
StepFunction = "Sequential", 
StepFunction = "Priority", 

Sequential cycles from top to bottom.  Priority is a little different - see [https://github.com/TimothyLuke/GnomeSequencer-Enhanced/wiki/Understarding-Priority](Priority)

## KeyPress
The PreMacro is a series of steps that are executed each key press.
...
PreMacro = {
  "/targetenemy [noharm][dead]",
  "/petautocastoff [group] Growl",
  "/petautocaston [nogroup] growl",
},

## Sequence - Mandatory
This is the series of steps that are executed.  One click = 1 line of execution.  The StepFunction will determine the next line.  There must be at least one line in this area.

...
"/castsequence Multi-Shot,Kill Command",
"/cast !Chimaera Shot",
"/cast !Dire Beast",
"/cast Cobra Shot",
"/cast Bestial Wrath",
"/cast Titan's Thunder",
"/cast A Murder of Crows",

What makes this powerful is that any in game command can be executed here.  For example you could have a line that outputs information to the player like:
    '/run print("Hellow World!")',

## KeyRelease
Similar to the KeyPress this runs after each keyclick.  It is common to put burst cooldowns and item uses like trinkets into this place.
...
KeyRelease = [[`
  
    `/startattack`
}
...

## Inner Loop -- PreMacro, LoopLimit and PostMacro

PreMacro are steps that are executed once as the macro starts.  PostMacro is a series of steps after the macro has run a number of times specified by the LoopLimit.

For example i'm using the logic of Sequential.  

EG PreMacro
– Line 1
Sequence
– Line 2
– Line 3
PostMacro
-Line 4
loopLimit 2

Will execute (one line per keypress)
KeyPress + Line 1 + KeyRelease
KeyPress + Line 2 + KeyRelease
KeyPress + Line 3 + KeyRelease
KeyPress + Line 2 + KeyRelease
KeyPress + Line 3 + KeyRelease
KeyPress + Line 4 + KeyRelease
then repeat to PreMacro.

Without a looplimit it will execute as:
KeyPress + Line 1 + KeyRelease
KeyPress + Line 2 + KeyRelease
KeyPress + Line 3 + KeyRelease
the return to line 2 until combat finishes.