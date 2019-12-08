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

Width of the outline, the value specifies the number of pixel of the width.

Note that the pixel width gets mantained only up to a certain distance, so really far away objects will not have smaller outlines. This is intentionally done in order to avoid really far away objects to be visually broken due to how the outlines take up more space than the object itself.

It also has a texture slot that accepts a greyscale texture to define different areas having a different size of the outline 