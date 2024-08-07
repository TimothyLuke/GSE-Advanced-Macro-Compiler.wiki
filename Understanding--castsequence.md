/castsequence allows you to create a rotation of abilities to be used in normal Macros.  WOW expects that this will be on a normal macro.  `/castsequence spell1, spell2, spell3` would cycle from spell1 to spell2 to spell3 to spell1 again.  Castsequences follow all the normal rules but have modifiers to reset the cycle back to the beginning.  Here is the documentation on CastSequences 
* https://warcraft.wiki.gg/wiki/MACRO_castsequence
* https://warcraft.wiki.gg/wiki/MACRO_cast
* https://warcraft.wiki.gg/wiki/Macro_conditionals

This is the most important things to be aware of with castsequences lines.  **Castsequence lines will also not progress to the next spell until the current spell is cast.**  for Example `/castsequence Judgement, Templar's Verdict`  This line will get stuck as Judgement generates 2 Holy Power but Templar's Verdict needs 3 Holy Power to cast.  This line will get stuck until you have 3 Holy Power.  No matter how many times you press it, it wont do anything.

Castsequences can be mixed into GSE sequences but you need to watch this limitation and turn it to an advantage.  Also when reading a castsequence in a GSE sequence it doesn't progress how you would immediately expect.

    Action 1: /cast spell1
    Action 2: /castsequence spell2, spell3, spell4 
    Action 3: /cast spell5

The way this works is that spell1 casts then moves to line two and attempts spell2 then moves to line 3 and attempts spell5. It then resets and starts again with spell 1.  If spell2 worked last time it now casts spell3, spell 5, spell 1 then if spell3 worked spell4 and on.

# Why does my castsequence get stuck?
THe first common problem is Generators and Spenders of a resource on the same line.  This leads to macros getting stuck.  Instead of a macro like `/castsequence Judgement, Templar's Verdict`  If its just the two spells make them two different cast lines.  For more complex examples like Demonology Warlocks put the generators into one castsequence and the spenders into another eg;
    /cast Life Tap 
    /castsequence [nochanneling] Doom, Demonbolt, Demonbolt, Demonbolt
    /castsequence [nochanneling] Call Dreadstalkers, Demonic Empowerment

# reset=time do not work with GS-E
/castsequence reset=15 spell1,spell2 is supposed to wait 15 seconds and then reset.  Except thats not what reset=15 means.  It means that if I dont press the button to attempt to use this spell in 15 seconds then reset.  The second you spam this button it resets the timer.  This only will work if its the only line in a GSE macro and nothing in PreMacro or PostMacro and you DONT HIT THE BUTTON.  

# Once per Target
A normal castsequence's behaviour is to repeat back to the beginning when you get to the end.  You can glitch a castsequence by putting a nonsensical name, essentially a fake ability that you do not know, at the end of a castsequence so it never repeats.  Doing this has the advantage that it doesn't lock the GCD so can be mixed with other spells.  Originally we would use `null` as the fake ability.  *This works till it doesn't and is random.  The name of what you put here is less important than putting something you don't know and will never know.*

```
/castsequence reset=target Agony, Corruption, null
/cast Shadowbolt
```
This action will cast Agony, Corruption then Shadowbolt over and over until we change targets.

# reset= not being followed with GSE
There is a WoW but at the moment where the resets are not being respected when used in a GSE Action.  #1498 is tracking that issue.  The work around is to make an ingame macro and put the name of that macro into the GSE Action instead of the macro commands.