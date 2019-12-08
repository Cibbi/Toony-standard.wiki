Welcome to the Toony standard official wiki!

In here you can find everything you need to know about what the different shader properties do.

## Main Section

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

This section is not under any dropdown cause contains some basic parameters that you will most likely always use (you use at least a texture, _right?_).

Here's the list of all the properties in this section:

* [Blend mode](https://github.com/Cibbi/Toony-standard/wiki/Blend-mode)
* [Cull mode](https://github.com/Cibbi/Toony-standard/wiki/Cull-mode)
* [Main texture](https://github.com/Cibbi/Toony-standard/wiki/Main-texture)
* [Normal](https://github.com/Cibbi/Toony-standard/wiki/Normal)
* [Occlusion](https://github.com/Cibbi/Toony-standard/wiki/Occlusion)
* [Emission](https://github.com/Cibbi/Toony-standard/wiki/Emission)
* [Tiling and offset](https://github.com/Cibbi/Toony-standard/wiki/Tiling-and-offset)

On the basic inspector level this sections also has a couple more parameters that have been put here from the toon ramp options, since that section is not available at this level.

* [Toon ramp](https://github.com/Cibbi/Toony-standard/wiki/Toon-ramp)
* [Ramp offset](https://github.com/Cibbi/Toony-standard/wiki/Ramp-offset)
* [Shadow intensity](https://github.com/Cibbi/Toony-standard/wiki/Shadow-intensity)

On the expert inspector you will get this additional parameters

* [MSOT map](https://github.com/Cibbi/Toony-standard/wiki/MSOT-map)

## Toon Ramp options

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

This section contains everything that has to do with the direct toon lighting.

NOTE: when this section is not enabled, the shader will revert to a standard like diffuse. This gives the ability to use this shader for more pbr like approaches but still having all the other settings.

* [Toon ramp](https://github.com/Cibbi/Toony-standard/wiki/Toon-ramp)
* [Ramp offset](https://github.com/Cibbi/Toony-standard/wiki/Ramp-offset)
* [Shadow intensity](https://github.com/Cibbi/Toony-standard/wiki/Shadow-intensity)
* [Occlusion ramp offset](https://github.com/Cibbi/Toony-standard/wiki/Occlusion-ramp-offset)

## Rim light options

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

This section is used to modify the rim light of the model.

* [Rim color](https://github.com/Cibbi/Toony-standard/wiki/Rim-color)
* [Rim intensity](https://github.com/Cibbi/Toony-standard/wiki/Rim-intensity)
* [Rim strength](https://github.com/Cibbi/Toony-standard/wiki/Rim-strength)
* [Rim sharpness](https://github.com/Cibbi/Toony-standard/wiki/Rim-sharpness)
* [Emissive rim](https://github.com/Cibbi/Toony-standard/wiki/Emissive-rim)

## Specular options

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

This section is for adding and customizing the specular reflections of the material.

* [Workflow](https://github.com/Cibbi/Toony-standard/wiki/Workflow)
  * [Metallic](https://github.com/Cibbi/Toony-standard/wiki/Metallic)
  * [Specular](https://github.com/Cibbi/Toony-standard/wiki/Specular)
* [Smoothness](https://github.com/Cibbi/Toony-standard/wiki/Smoothness)
* [Specular mode](https://github.com/Cibbi/Toony-standard/wiki/Specular-mode)
  * [Anisotropic](https://github.com/Cibbi/Toony-standard/wiki/Anisotropic)
  * [Fake](https://github.com/Cibbi/Toony-standard/wiki/Fake)
* [Indirect fallback](https://github.com/Cibbi/Toony-standard/wiki/Indirect-fallback)
* [Toony highlights](https://github.com/Cibbi/Toony-standard/wiki/Toony-highlights)
  * [Highlight ramp](https://github.com/Cibbi/Toony-standard/wiki/Highlight-ramp)
  * [Highlight ramp offset](https://github.com/Cibbi/Toony-standard/wiki/Highlight-ramp-offset)
  * [Highlight intensity](https://github.com/Cibbi/Toony-standard/wiki/Highlight-intensity)
* [Highlight patter](https://github.com/Cibbi/Toony-standard/wiki/Highlight-pattern)


## Detail options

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

This sections contains options to set detail maps that are highly tiled for adding more details to certain parts of the material.

* [Detail mask](https://github.com/Cibbi/Toony-standard/wiki/Detail-mask)
* [Detail intensity](https://github.com/Cibbi/Toony-standard/wiki/Detail-intensity)
* [Detail pattern](https://github.com/Cibbi/Toony-standard/wiki/Detail-pattern)
* [Detail normal](https://github.com/Cibbi/Toony-standard/wiki/Detail-normal)

## Subsurface scattering options

<table>
    <tr>
        <td><b>Minimum Inspector Level</b></td>
        <td>Normal</td>
    </tr>
    <tr>
        <td><b>Available since</b></td>
        <td>2.0</td>
    </tr>
</table>

This section is used to add the subsurface scattering effects on the material, useful for skin.

* [Thickness map](https://github.com/Cibbi/Toony-standard/wiki/Thickness-map)
* [Color](https://github.com/Cibbi/Toony-standard/wiki/SSS-color)
* [Distortion](https://github.com/Cibbi/Toony-standard/wiki/SSS-distortion)
* [Power](https://github.com/Cibbi/Toony-standard/wiki/SSS-power)
* [Scale](https://github.com/Cibbi/Toony-standard/wiki/SSS-scale)

## Outline options

<table>
    <tr>
        <td><b>Minimum Inspector Level</b></td>
        <td>Basic</td>
    </tr>
    <tr>
        <td><b>Available since</b></td>
        <td>2.0</td>
    </tr>
</table>

This section is used to add and modify the outlines of the material.

This section is available only on Opaque, Cutout and Dither [blend modes](https://github.com/Cibbi/Toony-standard/wiki/Blend-mode).

* [Outline texture](https://github.com/Cibbi/Toony-standard/wiki/Outline-texture)
* [Outline width](https://github.com/Cibbi/Toony-standard/wiki/Outline-width)
* [Horizontal offset](https://github.com/Cibbi/Toony-standard/wiki/Horizontal-offset)
* [Vertical offset](https://github.com/Cibbi/Toony-standard/wiki/Vertical-offset)
* [Emissive outline](https://github.com/Cibbi/Toony-standard/wiki/Emissive-outline)

## Stencil options

<table>
    <tr>
        <td><b>Minimum Inspector Level</b></td>
        <td>Expert</td>
    </tr>
    <tr>
        <td><b>Available since</b></td>
        <td>2.0</td>
    </tr>
</table>

This section is used to modify the stenciling parameters for both the material and it's outlines (if outlines are enabled).

If you have outlines enabled you will have 2 sets of the following parameters, one for the material itself and one for outlines.

* [Stencil ID](https://github.com/Cibbi/Toony-standard/wiki/Stencil-id)
* [Stencil comparison](https://github.com/Cibbi/Toony-standard/wiki/Stencil-comparison)
* [Stencil operation](https://github.com/Cibbi/Toony-standard/wiki/Stencil-comparison)

## Specular options (basic version)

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

This is the basic inspector level of the specular section and has only some features enabled.

* [Metallic](https://github.com/Cibbi/Toony-standard/wiki/Metallic)
* [Smoothness](https://github.com/Cibbi/Toony-standard/wiki/Smoothness)
* [Toony highlights](https://github.com/Cibbi/Toony-standard/wiki/Toony-highlights)

