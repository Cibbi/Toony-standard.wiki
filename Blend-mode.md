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

The blend mode, like in standard shader, will reflect the transparency properties of the object, as listed below:

#### Opaque

Opaque materials will be solid objects with no transparency or holes.

#### Cutout

Cutout materials will be solid objects, but with holes in it depending on the alpha channel of the [main texture](https://github.com/Cibbi/Toony-standard/wiki/Main-texture).

#### Fade

Fade materials are transparent objects that will get more and more transparent depending on the alpha channel of the [main texture](https://github.com/Cibbi/Toony-standard/wiki/Main-texture), when the alpha is 0, the object will be completely invisible.

#### Transparent

Transparent materials are similar to fade materials, but, unlike fade ones, cannot become completely invisible.
Long story short, the math behind transparent materials is more phisically accurate, so it makes it not disappear when the alpha is 0 (your windows aren't invisible after all).

#### Dither

Materials in this blend mode will have a dithering pattern based on the alpha channel, this is commonly used in games to simulate objects that are not inheritely transparent, but do let you see what's behind (for example, hair).
It can also be used to just simulate actual transparent materials, it has the advantage to still be less expensive than fully transparent objects, as well as not having sorting problems, but it has a worse look overall. 
The best use case for this blend mode is for hair.