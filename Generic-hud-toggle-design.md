## General hud toggle system

This system is based on an interceptor similar to Reshade and 3D Migoto: it wraps the DXGI device and device context and simply intercepts calls to those objects. It's key to have this in a dll which is named d3d11.dll or dxgi.dll. It would be great if it can be merged with reshade, but as reshade doesn't always work it might be a good idea to first try it out for ourselves based on a fork of reshade. 

### Hashes
This system intercepts Pixelshaders passed to the device context and blocks them if they match a pre-defined hash. This hash is calculated with code from 3D migoto's util.h, the fnv_64_buf function. This function calculates the hash of a buffer with a length. It contains a subtle bug as it assumes the length is always a multiply of 8, which might not be the case, so modulo the length first and subtract the result from the length to get a length within the data. For hashes this isn't that big of a deal. 

### Wrappers needed
There are two wrappers: one for the Device and one for the DeviceContext. The wrapper for the Device intercepts CreatePixelShader(). This interception gets us the buffer data and the length of the buffer so we can calculate the hash for the buffer data and assign it to the ID3D11PixelShader pointed object we receive in return. This is COM so avoid making the mistake the pointer is the value.

The ID3D11PixelShader object returned by `CreatePixelShader` is stored with the hash calculated from the buffer and length. In `PSSetShader` the ID3D11PixelShader instance is passed in and we can then look it up in our lookup and see whether its hash matches a list of blocked shaders. 

3D Migoto uses for hunting a 'skip' system, where it skips all draw calls which refer to the current hunted shader. This is cumbersome for us as it requires a lot of code. The other way it allows hunting is by replacing it with a pink coloring shader. This is easier and what we need: we'll replace the shader with a simple 'discard' shader for every pixel. 

3D migito's HackerContext.cpp, line 497 (BeforeDraw), shows how to switch the shader with the one we'll use for a shader that has to be hidden. We'll also use this system for hunting and for when a shader needs to be blocked, as it's effectively the same thing. Use the above reference to find the info we need to build this.

### How it works

* user presses a key which marks 'start hunting'. This clears the known hashes of shaders to block in memory
* as we know the pixel shaders currently active (through PSSetShader and CreatePixelShader), we can start with the first of the set as the *active* shader. The active shader is blocked to make it easy for the user to see what the current shader does
* user presses the 'next' and 'previous' keys to move through the list of active shaders. Each transition to a new shader makes that shader the 'active' one, making it blocked and the user can then see whether that shader is to be blocked
* if the active shader has to be blocked, the user presses the 'mark' key. The hash of the active shader is added to the list of shaders to block
* when the user is done, the user presses the 'end hunting' key and all hashes are written to a file. 
* at any time the user can press the 'toggle' key which will simply set the 'block' bool variable so all shaders matching the hashes currently in the list of shaders to block are blocked. 

#### Blocking shaders
When PSSetShader is called (happens for every draw call every frame), and the passed in shader object's hash value is in the list of shaders to block and the block boolean is true, the call is changed by passing null to the actual DeviceContext. If the shader isn't in the list of shaders to block, or the block boolean isn't true, the passed in shader object is passed on to the actual device context's PSSetShader method as-is. 

##### Investigation needed
It might be passing null instead of the real pixelshader results in black pixels, simply because there's no shading. This requires testing. If that's the case, we need to compile a generic shader which simply discards all pixels and pass the object of that shader instead of null. 