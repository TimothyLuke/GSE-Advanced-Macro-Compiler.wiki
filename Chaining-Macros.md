Zeo from WLM showed me this example of using a mod control to call another macro.  This example is for An Arcane Mage macro that on Alt calls a Burst  Macro.  This is showing the older GSE2 interface but the principle is the same. 

## Base Macro 
![Base Macro - MYARCANE](https://cdn.discordapp.com/attachments/218910059319656448/766149543829962792/unknown.png)
   
## Alt Modifier(Burst Macro) 
![Sub Macro](https://cdn.discordapp.com/attachments/218910059319656448/766149568748060702/unknown.png)

## How it Works
When the User presses Alt, This line in the base macro calls the other macro:
    /click [mod:Alt] MAGIMISSILES

## Dragonflight Specifics
Depending on whether you are using KeyDown or KeyUP (see [ActionButtonKeyDown vs ActionButtonKeyUp](https://github.com/TimothyLuke/GSE-Advanced-Macro-Compiler/wiki/ActionButtonKeyDown-or-ActionButtonKeyUp-and-Why-this-matters---Macro-Cycling-not-firing) ) you will need to add LeftButton at the end of the click command for KeyDown (GSE's default)
eg: `/click MYMACRO LeftButton t` for KeyDown where as you only need `/click MYMACRO` if using KeyUp

## NoButton
To click an action bar button instead of LeftButton you need to use NoButton eg `/click MultiActionBarButton1 NoButton`  This NoButton nomenclature is also required by Dragonflight for calling a GSE button from ConsolePort and BindPad.