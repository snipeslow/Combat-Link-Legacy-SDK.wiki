#  Add it to your avatar
Simply put the HUD mesh of your choice into your avatar's root, move it close to the head, and then parent constraint it. Do not directly parent the Hud to the head, this will make the HUD disappear due to how VRChat hides your head! Then hide the HUD by default and then toggle it on using [IsLocal](https://docs.vrchat.com/docs/animator-parameters#parameters) for only yourself!

# Add it to your world
This requires knowledge in UDON to proceed. Add in the CombatLinkManager prefab to your world and have your world set the variables on the manager for it to automatically send to the avatar HUDs! Make sure to add the ability to toggle it via a button, directed to a variable that controls CombatLink's active state!

## Implementing
Have a button that enables CombatLink by setting `CombatLinkManager.Active = true`.
You may have CombatLink active at the start of a world, but I do reccomend having a button to toggle it off!

All variables that can be set is found [here](https://github.com/snipeslow/Combat-Link/blob/main/CombatLink/Scripts/CombatLinkManager.cs), so read through it!

# Make a HUD
Making a HUD requires multiple sets of knowledge.

* Knowing how to model
* Knowing how to set vertex colors
* Knowing how to UV
* Knowing the shader you use for your HUD

Making a HUD is not simple as you have to make make them in conjunction with their own shader code. You can theoretically using existing shaders from other HUDs, but techniques used to filter what section of a mesh does what will need consulting with the shader's documentation or code.

# Make a shader
[Look at the CGINC file for all the functions you can read from. Please use the functions instead of reading the variables directly when you can!](https://github.com/snipeslow/Combat-Link/blob/main/CombatLink/Shaders/Includes/CombatLink_Shared.cginc)

Do not package the CGINC with your custom HUD shaders, as the CGINC will change as updates come.