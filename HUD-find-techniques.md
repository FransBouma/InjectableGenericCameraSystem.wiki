The code we made for [this](https://github.com/FransBouma/InjectableGenericCameraSystem/wiki/Generic-hud-toggle-design) can be used for finding the HUD. (Code is in a branch, https://github.com/FransBouma/InjectableGenericCameraSystem/tree/ShaderTogglerTestCode)

The code has to be reworked so it's just the Texturebind interception, a keyboard handler and a logger so we can grab the addresses of the texture objects passed to the texture bind function of Direct3D. We can then step through the textures in-game after injecting, and if the texture is a hud texture, we log the address to the console. When we have all addresses we simply copy the console contents to the clipboard and one by one we'll look them up in cheat engine while the game is still running. 

There, we'll check which code reads these values. That code is part of rendering the HUD. From there we can follow the path up to a function which renders it all and simply place a RET at the start. 

### Additional tricks

Additionally, one could search in the .exe memory area itself for 1.0f. Changing these to 0.0f could lead to a transparent HUD. At least with UE4 games this works. Once found, the value can then simply be used to toggle the HUD on/off.