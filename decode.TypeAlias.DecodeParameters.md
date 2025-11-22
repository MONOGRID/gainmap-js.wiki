[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParameters

# Type Alias: DecodeParameters

> **DecodeParameters** = `object` & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/decode/shared/types.ts:24](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/decode/shared/types.ts#L24)

Parameters for generic decoding

## Type Declaration

### gainMap

> **gainMap**: `Omit`\<`Texture`, `"image"`\> & `object`

A Texture containing the GainMap recovery image

#### Type Declaration

##### image

> **image**: `object`

###### image.height

> **height**: `number`

###### image.width

> **width**: `number`

### sdr

> **sdr**: `Omit`\<`Texture`, `"image"`\> & `object`

A Texture containing the SDR Rendition

#### Type Declaration

##### image

> **image**: `object`

###### image.height

> **height**: `number`

###### image.width

> **width**: `number`
