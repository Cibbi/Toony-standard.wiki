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

This parameter defines the type of indrect specular light that is going to be seen.

On 2.0 onwards this option will decide the fallback probe instead of always replacing it, unless you check the "always use fallback" checkbox, (available only if any option aside from "None")

#### Probe/None

The indirect specular source will be the scene specular probes.

On 2.0 onwards this option changed the name to "None2, standing for no fallbacks set.

#### Matcap

A matcap texture will be used to fake indirect specular fallback (the dedicated texture parameter input appears when this is selected).

#### Cubemap

A cubemap will be used to fake indirect specular fallback (the dedicated texture parameter input appears when this is selected).

#### Color

A color parameter will be used to fake indirect specular fallback (the dedicated color parameter input appears when this is selected).