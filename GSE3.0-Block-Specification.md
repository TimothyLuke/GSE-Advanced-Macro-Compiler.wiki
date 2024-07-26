Where in previous versions of GSE each line was one discreet action it was noted that sometimes you want to do an action that is more than one line.  you also at times want to not do some repeatative tasks every time.  GSE3 has moved from a single line to the concept of a "Block".

**In short a Block is a series of commands to be executed on a particular click.**  Each block has a type that defines what kind of block it is.

There are currently 5 types of blocks.
* Action - A normal series of macro commands for GSE to execute on this particular click
* Repeat - A variation on an Action block that is to be repeated within this main block every _n_ times
* Pause - An instruction to wait either a number of clicks or seconds before proceeding
* Loop - A series of Blocks to loop through before proceeding with the rest of the macro
* If - A choice between blocks

# Action
An Action is simply a Lua table consisting of strings that describe what to do.  These instructions form a "Stack" that wow processes top down.
```
{
    [1] = '~~KeyPress~~',
    [2] = '/cast [nomod] 53600',
    [3] = '~~KeyRelease~~',
    ['Type'] = 'Action'
}
```
**Note:** In GSE3 There is no KeyPress or KeyRelease.  These have been converted to GSE Macro Variables.  You must include these in each block you wish them to occur in.

# Repeat
A Repeat block is an Action block that is repeated inside the macro or the current Loop Block.  
```
{
    [1] = '~~KeyPress~~',
    [2] = '/cast [nomod] 53600',
    [3] = '~~KeyRelease~~',
    ['Type'] = 'Repeat',
    ['Interval'] = 3
}
```

In this example, if the macro had 6 lines and this was line one, this block would be automatically inserted at line 4 and then again at line 7.

# Pause
A Pause Block replaces the `/click pause n' from GSE2.  It can pause for either a number of clicks or milliseconds

To pause for 3 seconds:
```
{
    ['Type'] = 'Pause',
    ['MS'] = 3000
}
```

To pause for 3 clicks
```
{
    ['Type'] = 'Pause',
    ['Clicks'] = 3
}
```

To pause for the GCD
```
{
    ['Type'] = 'Pause',
    ['MS'] = "GCD"
}
```
Pauses work by counting clicks.  GSE’s is unable to tell time within the combat sandbox but if clicking at a consistent rate GSE knows that x clicks = 1 second.  If you are spamming at 250ms externally to the game, you would put 250 in the External MS field in GSE’s options.  This tells GSE that each click is 250ms so 4 clicks would be 1 second.  If the external value you use and the internal option value are not identical then the math will be wrong and GSE won’t be able to count correctly.

It should also be noted that for the pause to evaluate you still need to be clicking the button in game at the same rate.


# Loop
Loop Blocks replace the PreMacro, PostMacro and Internal Loop functions from GSE2  They allow for a macro to change execution type from Sequential to Priority and contain a series of Action Blocks to loop through.

```
[1] = {
    [1] = {
        [1] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod] 24275',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [2] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod] 20271',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [3] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod,combat] 26573',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [4] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod] 35395',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [5] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod,combat] 31935',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [6] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod] 35395',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [7] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod,combat] 31884',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [8] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod,@player,combat] 316958',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [9] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod] 20271',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [10] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod,combat] 26573',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [11] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod] 35395',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        },
        [12] = {
            [1] = '~~KeyPress~~',
            [2] = '/cast [nomod,combat] 31935',
            [3] = '~~KeyRelease~~',
            ['Type'] = 'Action'
        }
    },
    ['Type'] = 'Loop',
    ['Repeat'] = '3',
    ['StepFunction'] = 'Sequential'
},
[2] = {
    [1] = '~~KeyPress~~',
    [2] = '/cast [nomod] 31935',
    [3] = '~~KeyRelease~~',
    ['Type'] = 'Action'
},

```
In this example, the "2" block at the end is the block to be executed after the Loop is finished.  This repeats 12 Actions 3 times.

Note: You can have loops within loops.  Each Block has a StepFunction.  The default is Sequential.  Other Step Functions are defined https://github.com/TimothyLuke/GnomeSequencer-Enhanced/wiki/GSE3:-Advanced-Loop-Step-Functions---Priority-and-Reverse-Priority

# If
If blocks are one of the more complicated block types.  Similar to Loops they contain other blocks.  An If Block needs a variable that is truthy.  This means that if a bunch of code executes and returns something it is considered true and if instead it returns a nil or false it treats that as False.

The first is the Variable section - you now put the Implementation Reference into the If Block Variable field.  This allows you to use any function in the WoW API or an inline statement as well as GSE Variables.  

![image](https://github.com/user-attachments/assets/0dc5c731-9424-49b5-a730-b2901243803a)


You can also use `= true` and `= false` as the Variable to test the If Block

![image](https://github.com/user-attachments/assets/a57d25fa-bda5-42ec-93c7-77d2550c3d8b)

GSE Patrons can tab in the Variable block to get a popup
![image](https://github.com/user-attachments/assets/82775c11-dfca-4268-b20f-0c0077edb773)


The Block itself looks like the following.  The first set of actions is the True case while the second set is the False case.
```
{
    [1] = {  -- True Actions
        [1] = {
            [1] = "/say Variable returned True",
            ["Type"] = "Action"
        }
    },
    [2] = { -- False Actions
        [1] = {
            [1] = "/say Variable returned False",
            ["Type"] = "Action"
        }
    },
    ["Variable"] = "=GSE.V['MyVariable]()",
    ["Type"] = "If"
}
```

If blocks also have the limit that they are not able to be updated in combat.  When you zone or enter a dungeon or flag for PVP etc your macro template is recompiled and updated.  If blocks are only evaluated then.  As of 3.1.38 these are also evaluated when you change target so can do things dependant on the target selected.