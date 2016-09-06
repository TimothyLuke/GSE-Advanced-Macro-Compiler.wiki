/castsequence allows you to create a rotation of abilities to be used in normal Macros.  WOW expects that this will be on a normal macro.  `/castsequence spell1, spell2, spell3` would cycle from spell1 to spell2 to spell3 to spell1 again.  Castsequences follow all the normal rules but have modifiers to reset the cycle back to the beginning.  Here is the documentation on CastSequences 
* http://wow.gamepedia.com/Castsequence
* http://wow.gamepedia.com/MACRO_cast

This is the most important things to be aware of with castsequences lines.  **Castsequence lines will also not progress to the next spell until the current spell is cast.**  for Example `/castsequence Judgement, Templar's Verdict`  This line will get stuck as Judgement generates 2 Holy Power but Templar's Verdict needs 3 Holy Power to cast.  This line will get stuck until you have 3 Holy Power.  No matter how many times you press it, it wont do anything.

Castsequences can be mixed into GS-E sequences but you need to watch this limitation and turn it to an advantage.  Also when reading a castsequence in a GS-E sequence it doesn't progress how you would immediately expect.

    /cast spell1
    /castsequence spell2, spell3, spell4 
    /cast spell5

The way this works is that spell1 casts then moves to line two and attempts spell2 then moves to line 3 and attempts spell5. It then resets and starts again with spell 1.  If spell2 worked last time it now casts spell3, spell 5, spell 1 then if spell3 worked spell4 and on.

# Why does my castsequence get stuck?
THe first common problem is Generators and Spenders of a resource on the same line.  This leads to macros getting stuck.  Instead of a macro like `/castsequence Judgement, Templar's Verdict`  If its just the two spells make them two different cast lines.  FOr more complex examples like Demonology Warlocks put the generators into one castsequence and the spenders into another eg;
    /cast Life Tap 
    /castsequence [nochanneling] Doom, Demonbolt, Demonbolt, Demonbolt
    /castsequence [nochanneling] Call Dreadstalkers, Demonic Empowerment

# reset=time do not work with GS-E
/castsequence reset=15 spell1,spell2 is supposed to wait 15 seconds and then reset.  This only will work if its the only line in a GS-E macro and nothing in PreMacro or PostMacro. _ If that was the case why make it a GS-E macro when a normal macro will do?_  the problem is that you need to not press the macro for 15 seconds for the reset to come into play.  As soon as you spam you are not waiting 15 seconds.