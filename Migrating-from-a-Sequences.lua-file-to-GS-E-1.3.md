In old GnomeSequencer there used to be a single Sequences.lua file that looked like this:

    local GNOME, Sequences = ... -- Don't touch this

    Sequences["FrostDK"] = {
      specID = 251,
    author = "Draik",
    helpTxt = "Single Target",
    StepFunction = [[
		limit = limit or 1
		if step == limit then
			limit = limit % #macros + 1
			step = 1
		else
			step = step % #macros + 1
		end
	]],   PreMacro = [[
    /targetenemy [noharm][dead]
        ]],
    '/cast !Obliterate',
    '/cast Howling Blast',
    '/cast Plague Strike',
    '/cast Soul Reaper',
    '/cast Obliterate',
    '/cast Frost Strike',
    '/cast [combat] Pillar of Frost',
    '/cast [combat] Empower Rune Weapon',
    }

    Sequences['BloodDK'] = {
    specID = 250,
    author = "Draik",
    helpTxt = "Single Target",
    StepFunction = [[
		limit = limit or 1
		if step == limit then
			limit = limit % #macros + 1
			step = 1
		else
			step = step % #macros + 1
		end
	]],   PreMacro = [[
    /targetenemy [noharm][dead]
    	]],  '/cast !Death Coil',
    '/cast [combat]13',
    '/cast [combat]14',
    '/cast Outbreak',
    '/cast Icy Touch',
    '/cast Plague Strike',
    '/cast [combat]Blood Boil',
    '/cast [combat]Remorseless Winter',
    '/cast [combat]Vampiric Blood',
    '/cast Death Strike',
    '/cast Dancing Rune Weapon',
    '/cast Plague Leech',
    '/cast Death Strike',
    '/cast Death Coil',
    '/cast [combat]Blood Tap',
    '/cast Soul Reaper',
    "/cast Bone Shield",
    '/cast [combat] Rune Weapon',
    '/cast [combat] Anti-Magic Shell',
    '/cast Death Strike',
    '/cast [combat]Rune Tap',
    '/cast !Death Coil',
    }

To import this into GS-E 1.3, 
* Copy from the first `Sequences["sequencename"] = {`   to the last `}` in the file
* Open /gsse
* Paste into the sequence box
* Press Import.

![](https://images-ext-1.discordapp.net/eyJ1cmwiOiJodHRwOi8vaS5pbWd1ci5jb20vN3Y3WEt3RC5wbmcifQ.DefhrKvEmPiZR0W59J-r9pQEKdQ.png)

This will load all the sequences from your Sequences.lua file into GS-E 1.3