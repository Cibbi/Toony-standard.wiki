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