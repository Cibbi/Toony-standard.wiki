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

The operation that will be done in case of a successful comparison

Has these options:
* Keep: Keep the current contents of the buffer.
* Zero: Write 0 into the buffer.
* Replace: Write the reference value into the buffer.
* IncrementSaturate: Increment the current value in the buffer. If the value is 255 already, it stays at 255.
* DecrementSaturate: Decrement the current value in the buffer. If the value is 0 already, it stays at 0.
* Invert: Negate all the bits.
* IncrementWrap: Increment the current value in the buffer. If the value is 255 already, it becomes 0.
* DecrementWrap: Decrement the current value in the buffer. If the value is 0 already, it becomes 255.

(The descriptions are taken and adapted from [unity's documentation](https://docs.unity3d.com/Manual/SL-Stencil.html) about stencils)