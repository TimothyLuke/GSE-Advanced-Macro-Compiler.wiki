Keybinding was added in GSE with in The War Within.  Basically Blizzard changed the rules with TWW.  The short version is the new rule is that you cannot have a macro (like on your actionbar) call another macro (like a GSE Sequence).  What you need to instead, is KeyBind the GSE Sequence directly.

In the GSE main menu the KeyBinding button brings up the KeyBinding interface
![image](https://github.com/user-attachments/assets/b1554e9f-db8f-4591-8f1c-d805e282635f)

# KeyBinding UI
![image](https://github.com/user-attachments/assets/a08fd315-1c26-4667-bba2-407d0142f29e)
When you open KeyBindings, you will see a list on the left of your current KeyBindings.  Selecting these will allow for editing them on the right.  To set a KeyBinding Click the Button "Set Key to Bind" then hit the key or combination like SHIFT-Key.  There are Special KeyBindings available those are on the next Button.  When you bind it is binding for the spec you are in.  To bind another spec you need to change specs.

Your Sequences are in the drop down list.  By Default it will bind for All talent loadouts however you can select that this binding only works for specific loadouts.  When you change loadouts these bindings will change.
![image](https://github.com/user-attachments/assets/f467e376-91a5-45b0-adc9-97bb1718d967)

## Special KeyBindings
Special Keybindings allow for the keybinding of Controllers and other keybinds that are not always present in WoW.  WoW listens to these keybinds but they are not present for everyone so the KeyBind Button doesn't always recognise them.
![image](https://github.com/user-attachments/assets/4a744d43-978c-412b-9123-e917c6707c10)

## Xbox Specifics
- PAD1         = 'Xbox/A'
- PAD2         = 'Xbox/B'
- PAD3         = 'Xbox/X'
- PAD4         = 'Xbox/Y'

Some people have reported that they needed to /reload for the Controller to work after KeyBinding.

# Sky Riding when using Keybinds
Dragonflight added a special toolbar for "Sky Riding" formerly known as Dragon Riding.  If you keybound Keys 1-7 to GSE those keys are no longer bound to the SkyRiding Action bar.  You can still use these buttons for SkyRiding but you have to add an override into your macrotext.  the mod `[flying]` is used to determine if you are flying.

![image](https://github.com/user-attachments/assets/de510407-7a1f-49aa-975e-fd1a8279c7c4)


# Manually clearing all KeyBinds
`/run GSE_C.KeyBindings = {}`