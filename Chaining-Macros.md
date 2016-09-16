Zeo from WLM showed me this example of using a mod control to call another macro.  This example is for A Shadow Priest macro that on Shift calls a Dot applying Macro.

## Base Macro 
    Sequences['Sha-Dps'] = {
    author="Zeø@Twisting Nether",
    specID=258,
    version=45,
    source = "Local",
    helpTxt = "Talents: 1212231",
    icon='INV_MISC_QUESTIONMARK',
    lang="enUS",
    PreMacro=[[
    /cast [mod:ctrl] Silence
    /cast [mod:alt] Void Torrent
    /click [mod:shift] Sha-DoTs
    /targetenemy [noharm][dead]
    ]],
    "/cast Void Eruption",
    "/cast Mind Blast",
    "/cast [nochanneling] Mind Flay",
    "/cast [combat] Mindbender",
    "/cast Void Eruption",
    "/cast Shadow Word: Death",
    "/cast [nochanneling] Mind Bomb",
    "/cast [nochanneling] Vampiric Embrace",
    PostMacro=[[
    ]],
    }

## Shift Modifier(DoT Macro) 
    Sequences['Sha-DoTs'] = {
    author="Zeø@Twisting Nether",
    specID=258,
    version=12,
    source = "Local",
    helpTxt = "Talents: 1212231",
    icon='INV_MISC_QUESTIONMARK',
    lang="enUS",
    PreMacro=[[
    /targetenemy [noharm][dead]
    ]],
    "/castsequence  reset=target,5  Shadow Word: Pain, Vampiric Touch",
    PostMacro=[[
    ]],
    }

## How it Works
When the User presses Shift, This line in the base macro calls the other macro:
    /click [mod:shift] Sha-DoTs
