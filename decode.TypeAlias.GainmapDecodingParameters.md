[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainmapDecodingParameters

# Type Alias: GainmapDecodingParameters

> **GainmapDecodingParameters** = `object`

Defined in: [src/decode/types.ts:11](https://github.com/MONOGRID/gainmap-js/blob/bb90582b8da73be52fe502c56fafb9333fc51cb0/src/decode/types.ts#L11)

Necessary parameters for decoding a Gainmap

## Properties

### maxDisplayBoost

> **maxDisplayBoost**: `number`

Defined in: [src/decode/types.ts:21](https://github.com/MONOGRID/gainmap-js/blob/bb90582b8da73be52fe502c56fafb9333fc51cb0/src/decode/types.ts#L21)

The maximum available boost supported by a display, at a given point in time.

#### Remarks

This value can change over time based on device settings and other factors,
such as ambient light conditions, or how many bright pixels are on the screen.

Non Logarithmic space
