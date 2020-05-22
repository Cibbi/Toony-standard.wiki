<table>
    <tr>
        <td><b>Minimum Inspector Level</b></td>
        <td>Expert (always available from its menu)</td>
    </tr>
    <tr>
        <td><b>Available since</b></td>
        <td>2.0</td>
    </tr>
</table>

The texture packer tool is your go to when you need to put different texture channels into a single one.
You can open this tool from Tools/Cibbi/TS Texture packer.

This will also be your bread and butter if you're using the shader in Expert mode, since in here you have to manually generate the [MSOT map](https://github.com/Cibbi/Toony-standard/wiki/MSOT-map). Don't worry, in this case you won't have to always go to the window to generate that texture, it's already incuded inside the inspector, and in this case it will also automatically apply the texture once it's saved.

The window contains 4 slots, one for each texture channel (RGBA), and each slot has some options:
* RGBA selector: This will select the channel of the texture you want to use
* Invert Toggle: This will invert the texture channel, meaning that a value of 1 would become 0 and a value of 1 would become 0, useful in cases where, for example, you have a roughness map and you want a smoothness map.
* Default: In case of no texture in this slot, this will be the default value of that channel.

You also have the possibility to select the resolution of the generated texture. 
Keep in mind that while having different texture sizes for the inputs will be handled fine, generating bigger textures than what the original ones are do not actually increase the detail of the texture, this is not an upscaler.

