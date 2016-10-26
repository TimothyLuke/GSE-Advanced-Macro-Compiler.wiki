Gnome Sequencer now supports addon packs. GS-Core will work as it always has but you can create optional addon packs as long as they start with GS- in the name and are set to Load on Demand.

Create a folder called GS-NewMacros
Inside that folder make two files with a text editor:
- GS-NewMacros.toc
- NewSequences.lua

Inside GS-NewMacros.toc:

`  ## Interface: 70000`
  `## Title: GS New Macros`
  `## Notes: A sample random collection of new macros`
  `## Author: Draik`
  `## Version: r1`
  `## RequiredDeps: GS-Core`
  `## LoadOnDemand: 1`
  
  `NewSequences.lua`
  `loaded.lua` 

Start the first line of the NewSequences.lua with the following line then continue as before:

`local GNOME, Sequences = ...`

in the loaded.lua file

`local KnownSequences = {}`
`for k,_ in pairs(Sequences) do`
  `KnownSequences[k] = true`
  `Sequences[k].source = GNOME`
  `Sequences[k].authorversion = modversion`
`end`

`GSImportLegacyMacroCollections(Sequences)`

Using the GS API, you can do more things post load.  For examples 
*  https://github.com/TimothyLuke/GnomeSequenced-Enhanced/blob/master/GS-DraikMacros/loaded.lua
*  https://github.com/TimothyLuke/GS-HighPerformanceMacros/blob/master/loaded.lua

# Youtube Example
[![YouTube Video](https://img.youtube.com/vi/CpR3yCGY8zg/0.jpg)](https://youtu.be/CpR3yCGY8zg?t=291)

# Administratively Disabling a Sequence in a Mod

To do this add this line into your lua file AFTER the sequence.  eg:


    Sequence["DisabledSequence"] = {
    -- Sequence stuff goes here
    }

    GSMasterOptions.DisabledSequences["DisabledSequence"] = true

