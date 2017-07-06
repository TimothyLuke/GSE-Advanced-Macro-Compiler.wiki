
PreMacro are steps that are executed once as the macro starts.  PostMacro is a series of steps after the macro has run a number of times specified by the LoopLimit.

For example i'm using the logic of Sequential.  

EG 
* PreMacro
* * Line 1
* Sequence
* * Line 2
* * Line 3
* PostMacro
* * Line 4
* LoopLimit 2

Will execute (one line per keypress)
* KeyPress + Line 1 + KeyRelease
* KeyPress + Line 2 + KeyRelease
* KeyPress + Line 3 + KeyRelease
* KeyPress + Line 2 + KeyRelease
* KeyPress + Line 3 + KeyRelease
* KeyPress + Line 4 + KeyRelease
then repeat to PreMacro

Without a looplimit it will execute as:
* KeyPress + Line 1 + KeyRelease
* KeyPress + Line 2 + KeyRelease
* KeyPress + Line 3 + KeyRelease
the return to line 2 until combat finishes.