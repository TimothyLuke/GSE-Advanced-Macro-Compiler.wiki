GSE has two modes that can be used to activate a GSE Sequence.  Each mode requires you to make choices about how your UI is going to operate.    Actionbar Overrides embed the GSE sequence onto an Actionbar Button.  A keybind bypasses teh action button and access tke Sequence directly via the keystroke.  Your choices on these modes will also affect all characters. For example if you Keybind 2 on one character and then set an Actionbar override for another with the key of 2 as its bind you will find that you have to keep setting things up.  Both modes have plusses and minuses so read through this fully before starting.  

# Actionbar Overrides
Actionbar Overrides put the GSE Sequence onto an Actionbar Button.  The easy way to do this is to rightclick an actionbar button and select the GSE Sequence.  This will also setup any settings that need to be set in GSE.

<img width="564" height="331" alt="image" src="https://github.com/user-attachments/assets/c58407d9-4579-44ee-a898-f7f67d69ba9d" />

If this option is not present you may need to turn it on in GSE's Options.

## The more technical information about Actionbar Overrides

While KeyBinds work they don't have the immediate feedback that the old dragging the macro to the action bar had.  They also make using things like SkyRiding and Vehicles more complicated.  An Actionbar Override instead overrides your actionbar slot and puts the GSE Sequence directly there.  Use the [/fstack command](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/wiki/KeyBinding-and-Actionbar-Overrides#fstack) to find the actionbar button. This will only work if the slot is empty.  You bind them similar to a KeyBind but they work without changing your WoW Keybinds and you can simply put a spell back into the slot to use it instead. *Note: This works for the Standard Actionbars, ElvUI, NDui, Bartender4 and ConsolePort. This will not work for Dominos ... yet! Any mod that replaces or changes the default WoW Actionbars will need a custom implementation that I will look at on request.*

![{02DEF1D5-E98D-4925-AD7B-58B744FA0DA6}](https://github.com/user-attachments/assets/fcc83f87-69c0-497d-b637-046c05fec06a)

The ElvUI/ConsolePort/Bartender4/NDui version has some benefits over standard action bars.
- GSE Logo to show it's ready.  Normal Actionbars can sometimes show an Empty slot.
- All forms including override bar and vehicles supported. These two forms are hit-and-miss with normal Actionbars.

The ElvUI/ConsolePort/Bartender4/NDui version has the following known limitations
- When switching off a mount in combat the actionbar is unable to swap back to a GSE Sequence until you leave combat._  **The work around for this for Dungeons like Dawnbreaker is to switch to Steadyflight at the beginning of the dungeon.**_

## Main Actionbar Paging - Rogue and Druid
When using a LibActionButton based action bars (ElvUI, BarTender4, ConsolePort, NDui) and playing on a class that pages an action bar, like Druids and Rogues, to specify that a bind should happen on a specific page Look for Paging in ElvUI's options or State Configuration in BarTender 

![image](https://github.com/user-attachments/assets/9d356402-9702-413e-86d5-90c91adf6ac1)

### NDui Specific States
NDui doesn't have a complete interface to manage Actionbar States from LibActionBar.

To configure a Druid's state, `/tinspect button` then look at the `_state_action`. 
![Image](https://github.com/user-attachments/assets/997b440a-b250-4f6b-b3c7-e744d6880ea7)

Compare this to the state_actions - Click the N/A next to state_actions
![Image](https://github.com/user-attachments/assets/c83ef7e3-f686-4139-81f9-b2247c2b2d68)

Use the state where this button appears on the right eg if 101 use state 9 in GSE's Keybindings
![Image](https://github.com/user-attachments/assets/86abb681-049b-48a8-a8d2-d5bc1a99c312)

## CVar ActionButtonUseKeyDown must be false
It is worth noting that Actionbar Override functionality also depends on the https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/wiki/CVAR-ActionButtonUseKeyDown.--Why-this-matters:--Macro-Cycling-not-firing setting being set to KeyUp (ActionButtonUseKeyDown Disabled on the Troubleshooting tab).*

The last step that may needed if the Override doesn't immediately work after checking the value of ActionButtonUseKeyDown. You may need to change your bindings as a once off from SetBinding (Default) to SetBindingClick. If this is saved with /run SaveBindings(1) it will apply to all characters.  If saved per character instead it will need to be done for each character.

*eg To bind ActionButton2 to the normal 2 key
run these two commands to update the bind and save it
```
/run SetBindingClick("2", "ActionButton2", _G["ActionButton2"])
/run SaveBindings(1)
```
*Note* `/run SaveBindings(1)` can save per character as `/run SaveBindings(2)`

- Normal Actionbar Example
[![Watch the video]](https://github.com/user-attachments/assets/264f8ff8-109d-4249-9bdf-f331099d6764)

- ElvUI Actionbar Example
[![Watch the video]](https://github.com/user-attachments/assets/fe885f67-b99a-4e77-9fdc-44960789b407)

- ConsolePort Example
https://github.com/user-attachments/assets/70826a88-b75f-4e92-9792-2aeda4efb332


## Troubleshooting Overrides
### Sequence not firing
- Install the WeakAuras found at https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/wiki/Using-a-WeakAura-to-track-a-GSE-Sequence
-- If the WeakAuras are triggering then the issues is ActionButtonKeyDown is set to true.  Go to Troubleshooting and untick this.
-- If the WeakAuras are not triggering then its a KeyBinding Issue

### Some vehicles use the "Override Bar" not the Vehicle bar
- Leave the following in your sequences to trigger the Override Bar.  `/click [overridebar] OverrideActionBarButton1` Change the number at the end for the corresponding OverrideActionBarButton.  Again use /fstack to find its name

### MultiClick Buttons
If you primarily use Actionbar Overrides instead of Keybinds, on the Troubleshooting tab ensure "Use Multiclick Buttons" is set to False or empty.

# Keybinding
Keybinding was added in GSE with in The War Within.  Basically Blizzard changed the rules with TWW.  The short version is the new rule is that you cannot have a macro (like on your actionbar) call another macro (like a GSE Sequence).  What you need to instead, is KeyBind the GSE Sequence directly.

In the GSE main menu the KeyBinding button brings up the KeyBinding interface
![image](https://github.com/user-attachments/assets/21bd6d16-6d9b-4600-b89e-e62f22b3b604)

## KeyBinding UI
![{E486AC9E-3338-45B1-BA29-C563B86E3EB2}](https://github.com/user-attachments/assets/d0dc4e10-a886-4a74-8d5a-1344e0da75df)
When you open KeyBindings, you will see a list on the left of your current KeyBindings.  Selecting these will allow for editing them on the right.  To set a KeyBinding Click the Button "Set Key to Bind" then hit the key or combination like SHIFT-Key.  There are Special KeyBindings available those are on the next Button.  When you bind it is binding for the spec you are in.  To bind another spec you need to change specs.

Your Sequences are in the drop down list.  By Default it will bind for All talent loadouts however you can select that this binding only works for specific loadouts.  When you change loadouts these bindings will change.
![image](https://github.com/user-attachments/assets/ad097452-2b30-46ec-91e9-1ce27751433e)

**Note:** *Even if you plan on using Talent Loadout specific keybinds, still set a default specialisation level keybind. WoW’s Talent API works until it doesn’t and you can be in no man’s land without a fallback.* GSE’s order of operations when you change loadouts or specialisation is that it will apply specialisation level keybinds and then overwrite/rebind the Talent Loadout level keybinds over the top.

## Controllers
Controllers can be KeyBound in the same manner as any keyboard or mouse control.  The GamePad must be enabled in WoW via the `/Console GamePadEnable 1` command.

## Xbox Specifics
- PAD1         = 'Xbox/A'
- PAD2         = 'Xbox/B'
- PAD3         = 'Xbox/X'
- PAD4         = 'Xbox/Y'

# Sky Riding when using Keybinds
Dragonflight added a special toolbar for "Sky Riding" formerly known as Dragon Riding.  If you keybound Keys 1-7 to GSE those keys are no longer bound to the SkyRiding Action bar.  You can still use these buttons for SkyRiding but you have to add an override into your macrotext.  the mod `[flying]` is used to determine if you are flying.

![image](https://github.com/user-attachments/assets/de510407-7a1f-49aa-975e-fd1a8279c7c4)

An alternate solution is to "click" the Actionbar button corresponding to where your KeyBind used to be.  This will also work for Vehicles.
```
/click [flying][vehicleui][overridebar][possessbar] ActionButton2
```
Note: The ActionButton2 may have a different name if you are using a mod like ElvUI or Bartender.  To find out what the name is, hover over the button and use the command `/fstack`.  After you have the name use the same command to turn off fstack.

### /fstack
![image](https://github.com/user-attachments/assets/f8d81dc3-3636-4cd0-89b4-827de72b3d87)

## Troubleshooting
### Tracking Macro Conditional Mods
GSE has an option on the Troubleshooting tab that will spam what mods have been seen when you try to use a sequence.  It prints to your default chat window and is useful in figuring out if your mod keys are getting through.

![image](https://github.com/user-attachments/assets/55215753-4744-42c4-9594-264390276bc8)
![image](https://github.com/user-attachments/assets/fd6b04ec-f8cb-4f1f-98f0-a136dd6a0e8a)
You will need to Reload your UI when you turn this on or off.

There is also the ability to monitor this with a [WeakAura](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/wiki/Using-a-WeakAura-to-track-a-GSE-Sequence#monitor-mod-keys-and-keybinds).

### Multiclick Buttons
If you primarily use KeyBinds instead of Actionbar Overrides, on the Troubleshooting tab ensure "Use Multiclick Buttons" is set to True or checked.

# Useful Commands
## Manually clearing all KeyBinds
`/run GSE_C.KeyBindings = {}`
You will need to logout and back in after running this command.

## Manually clearing all Overrides
`/run GSE_C.ActionBarBinds = {}`
You will need to logout and back in after running this command.

## Reloading KeyBinds
`/run GSE.ReloadKeyBindings()`
