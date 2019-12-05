<table>
    <tr>
        <td><b>Minimum Inspector Level</b></td>
        <td>Normal</td>
    </tr>
    <tr>
        <td><b>Available since</b></td>
        <td>1.0</td>
    </tr>
</table>

An occlusion map is commonly used to determine how much indirect light can be visible on the material, in this shader is used mainly for the indirect specular.
Why is it in the main section instead of the specular one? Main reason is cause is also used for the [occlusion ramp offset](https://github.com/Cibbi/Toony-standard/wiki/Occlusion-ramp-offset), so i prefer to keep it here.

### Normal level

On this inspector level you have a texture slot and a slider for the occlusion effect.

The occlusion map is not actually used by the shader directly, but it's used to generate it's own [MSOT map](https://github.com/Cibbi/Toony-standard/wiki/MSOT-map) by sampling the red channel of the occlusion map.

### Expert level

On this inspector level you only have the slider for the intensity of the occlusion effect. This is due to the fact that the occlusion map is sampled from the [MSOT map](https://github.com/Cibbi/Toony-standard/wiki/MSOT-map) and on expert level i assume people can handle making that texture by their own for more flexibility.