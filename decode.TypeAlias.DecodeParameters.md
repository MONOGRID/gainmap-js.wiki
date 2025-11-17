[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParameters

# Type Alias: DecodeParameters

> **DecodeParameters** = `object` & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/decode/shared/types.ts:24](https://github.com/MONOGRID/gainmap-js/blob/0d85becd0e8b79fc5adfb5bbd757e35e032ee77e/src/decode/shared/types.ts#L24)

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
