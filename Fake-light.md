<table>
    <tr>
        <td><b>Minimum Inspector Level</b></td>
        <td>Normal</td>
    </tr>
    <tr>
        <td><b>Available since</b></td>
        <td>1.0</td>
    </tr>
    <tr>
        <td><b>Removed since</b></td>
        <td>2.0</td>
    </tr>
</table>

Fake light is used to determine if the shader should fake a light in case there is no directional light in the world or not.

It has a light color value, and 3 sliders used to determine the direction of the light direction vector.

This option has been removed since the 2.0 update due to how the shader can now get a coherent light direction in most cases, making this option effectively useless.