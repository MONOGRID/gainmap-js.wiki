[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainmapDecodingParameters

# Type Alias: GainmapDecodingParameters

> **GainmapDecodingParameters** = `object`

Defined in: [src/decode/types.ts:11](https://github.com/MONOGRID/gainmap-js/blob/244748216866a40c1e424bfff9084eb169523296/src/decode/types.ts#L11)

Necessary parameters for decoding a Gainmap

## Properties

### maxDisplayBoost

> **maxDisplayBoost**: `number`

Defined in: [src/decode/types.ts:21](https://github.com/MONOGRID/gainmap-js/blob/244748216866a40c1e424bfff9084eb169523296/src/decode/types.ts#L21)

The maximum available boost supported by a display, at a given point in time.

#### Remarks

This value can change over time based on device settings and other factors,
such as ambient light conditions, or how many bright pixels are on the screen.

Non Logarithmic space
