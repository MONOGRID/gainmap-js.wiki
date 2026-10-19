[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainmapDecodingParameters

# Type Alias: GainmapDecodingParameters

> **GainmapDecodingParameters** = `object`

Defined in: [src/decode/shared/types.ts:8](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/shared/types.ts#L8)

Parameters related to the display used for decoding

## Properties

### maxDisplayBoost

> **maxDisplayBoost**: `number`

Defined in: [src/decode/shared/types.ts:18](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/shared/types.ts#L18)

The maximum available boost supported by a display, at a given point in time.

#### Remarks

This value can change over time based on device settings and other factors,
such as ambient light conditions, or how many bright pixels are on the screen.

Non Logarithmic space
