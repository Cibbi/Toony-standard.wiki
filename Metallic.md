<table>
    <tr>
        <td><b>Minimum Inspector Level</b></td>
        <td>Basic</td>
    </tr>
    <tr>
        <td><b>Available since</b></td>
        <td>1.0</td>
    </tr>
</table>

This parameter defines if the material is metallic or not, and is available only in the metallic workflow. 

While you have the option to have whatever value between 0 and 1 keep in mind that you should have either 0 or 1, cause interemediate values represent conditions that are not possible in real life, _But since is a game nobody can stop you from doing just that_.

This parameter has also differences based on the inspector mode you selected.

### Basic level

On the basic level you only have a slider to decide whenever a material is metallic or not.

### Normal level

On this level you have the ability to set both the slider and a metallic map to map areas of you model to be metallic or not. If you use a metallic map, you should keep the slider set to 1.
 
The metallic map is not actually used by the shader directly, but it's used to generate it's own [MSOT map](https://github.com/Cibbi/Toony-standard/wiki/MSOT-map) by sampling the red channel of the metallic map.

### Expert level

On this level you only have a slider to decide whenever a material is metallic or not. This is due to the fact that the metallic map is sampled from the [MSOT map](https://github.com/Cibbi/Toony-standard/wiki/MSOT-map) and on expert level i assume people can handle making that texture by their own for more flexibility.