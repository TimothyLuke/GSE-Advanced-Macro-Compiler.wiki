# GSStaticPriority

GSStaticPriority is defined https://github.com/TimothyLuke/GnomeSequenced-Enhanced/blob/master/GS-Core/startup.lua#L187

It is a shorter way of writing 

    StepFunction = [[
		stepa = "12123123412345"

		limit = string.len(stepa) or 1
		if stepc == nil then
			stepc = 1
		end
		if stepc >= limit then
			stepc = 1
		else
			stepc = stepc + 1
		end
		step = tonumber(strsub (stepa, stepc, stepc))
	]],

Essentially it works through lines from top to bottom but when it gets a successful spell cast it resets to the beginning.

I'm starting with this sequence and going to break down how it behaves

    Sequences['MonkST'] = {
    specID = 269,
    author = "Bonse",
    helpTxt = "WW Monk Talents; 3233132",
    StepFunction = GSStaticPriority,
    PreMacro = [[
    /targetenemy [noharm][dead]
    ]],
    '/cast [nochanneling] Touch of Death',
    '/cast [nochanneling] Rising Sun Kick',
    '/cast [nochanneling] Fists of Fury',
    '/cast [nochanneling] Whirling Dragon Punch',
    '/castsequence [nochanneling] Tiger Palm, Blackout Kick',
    '/cast [nochanneling] Chi Burst',
    '/castsequence [nochanneling] Blackout Kick, Tiger Palm',
    PostMacro = [[
    ]],
    }

Assumption you cast a spell and its in the initial areas and it stays on cooldown. Any of these popping off cooldown resets things.

## Pass 1:
Touch of Death
(Reset)

## Pass2:
Touch of Death – if unavailable move on
Rising Sun Kick
(Reset)

## Pass3:
Touch of Death – if unavailable move on
Rising Sun Kick – if unavailable move on
Fists of Fury
(Reset)

## Pass4:
Touch of Death – if unavailable move on
Rising Sun Kick – if unavailable move on
Fists of Fury – if unavailable move on
Whirling Dragon Punch
(Reset)

## Pass5:
Touch of Death – if unavailable move on
Rising Sun Kick – if unavailable move on
Fists of Fury – if unavailable move on
Whirling Dragon Punch – if unavailable move on
Attempt Tiger Palm. If this worked set this line to Blackout Kick for next time otherwise leave it as TP
(Reset)

## Pass6 – (TP worked at 5):
Touch of Death – if unavailable move on
Rising Sun Kick – if unavailable move on
Fists of Fury – if unavailable move on
Whirling Dragon Punch – if unavailable move on
Attempt Blackout Kick. If this worked set this line to TP for next time. If not move on
Chi Burst
(Reset)

## Pass7 – (TP worked at 5, BK worked at 6):
Touch of Death – if unavailable move on
Rising Sun Kick – if unavailable move on
Fists of Fury – if unavailable move on
Whirling Dragon Punch – if unavailable move on
Attempt TP. If this worked set this line to BK for next time. If not move on
Chi Burst – if unavailable move on
Attempt Blackout Kick. If this worked set this line to TP for next time.
(Reset)