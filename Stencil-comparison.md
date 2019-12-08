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

The type of comparison that will be done between the stencil buffer and the id set.

Has these options:
* Disabled: doesn't do anything (default).
* Never: Make the stencil test always fail.
* Less: Only render pixels whose reference value is less than the value in the buffer.
* Equal: Only render pixels whose reference value equals the value in the buffer.
* LessEqual: Only render pixels whose reference value is less than or equal to the value in the buffer.
* Greater: Only render pixels whose reference value is greater than the value in the buffer.
* NotEqual: Only render pixels whose reference value differs from the value in the buffer.
* GreaterEqual: Only render pixels whose reference value is greater than or equal to the value in the buffer.
* Always: Make the stencil test always pass.

(The descriptions are taken and adapted from [unity's documentation](https://docs.unity3d.com/Manual/SL-Stencil.html) about stencils)
