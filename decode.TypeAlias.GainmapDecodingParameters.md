[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainmapDecodingParameters

# Type Alias: GainmapDecodingParameters

> **GainmapDecodingParameters** = `object`

Defined in: [src/decode/shared/types.ts:8](https://github.com/MONOGRID/gainmap-js/blob/6570966b3c16dc86d68a1f9848d7683bbef9e206/src/decode/shared/types.ts#L8)

Parameters related to the display used for decoding

## Properties

### maxDisplayBoost

> **maxDisplayBoost**: `number`

Defined in: [src/decode/shared/types.ts:18](https://github.com/MONOGRID/gainmap-js/blob/6570966b3c16dc86d68a1f9848d7683bbef9e206/src/decode/shared/types.ts#L18)

The maximum available boost supported by a display, at a given point in time.

#### Remarks

This value can change over time based on device settings and other factors,
such as ambient light conditions, or how many bright pixels are on the screen.

Non Logarithmic space
