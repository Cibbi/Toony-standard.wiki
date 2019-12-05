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

When in anisotropic specular mode 2 more options gets added.

The first one is the simplest one, it tells the anisotropy of highlight, like metallic and smoothness you have both a slider and a texture map.

The second one is a texture called tangent map that is used to control the direction of the anisotropic highlight.

The specular probe used (being it the world's one or a custom fallback) will be warped based on anisotropy.