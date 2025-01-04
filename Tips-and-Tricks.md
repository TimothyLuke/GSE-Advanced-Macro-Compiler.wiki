# Classic
## Handling Different Specs in Classic Variants within GSE
The Classic WoW variants do not have Retail's spec APIs.  THis means that GSE cant swap sequences based on the spec chosen.  There are a couple of different techniques that can be used but the simplest way is to test if an ability is known using an If Block.

The API `IsSpellKnown()` will tell you if a player or your pet knows a spell.  It is documented https://warcraft.wiki.gg/wiki/API_IsSpellKnown but in the screenshot you can see how this is used in the Variable part of the IF block.  20928 is the Spell ID for Holy Shield which this paladin doesn't know in this spec.  If I put the Prot stuff into the True side, I can then put the Prot Sequence into the false side.

![](https://cdn.discordapp.com/attachments/1268725125646258176/1325241920494108692/image.png?ex=677b1337&is=6779c1b7&hm=529e5d98f6aff13b577ac3605e9d7ec667d7aecd239bb156a7799c8f49257973&)

This technique can also be used on Retail.  More information on IF blocks is located at https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/wiki/GSE-3.2-Block-Specification#if