## Creating your coding environment
<p>To begin creating mods for ZombiU simply clone or download this repository and extract its contents to a folder of your choosing. Open the solution in visual studio, then delete the ZLauncher and ZInjector projects from the solution. Then you can then write your code in the TemplateMod project and compile it to create your mod.dll. From this point on you can start creating your ZombiU mod.</p>
<b> The ZLoader project must exist in your coding environment in order to compile your mod. </b>

## Updating your mod for the latest mod loader versions
<p>Unfortunately, as more aspects of the mod loader change over time, some aspect of your mod will break. I try to ensure backwards compatibility but sometimes this is impossible. If your mod breaks as a result of a mod loader update, you will have to update your mod to the latest version and resolve the conflicts that are causing the incompatibility.</p>

> 1. Start by downloading the code from this repository. Then replace the ZLoader project in your environment with the one from this repository. 
> 2. Then inside of the template mod project, replace everything but the dllmain.cpp file.
> 3. resolve any conflicts that arise such as changes in a function's parameters or call convention.


