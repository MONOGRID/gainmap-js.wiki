[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParameters

# Type Alias: DecodeParameters

> **DecodeParameters** = `object` & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/decode/types.ts:27](https://github.com/MONOGRID/gainmap-js/blob/bccbb11c9f2359e0b075996835736d73f7a3946c/src/decode/types.ts#L27)

## Type declaration

### gainMap

> **gainMap**: `Texture`

An Texture containing the GainMap recovery image

### renderer?

> `optional` **renderer**: `WebGLRenderer`

WebGLRenderer used to decode the GainMap

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Options to use when creating the output renderTarget

### sdr

> **sdr**: `Texture`

An Texture containing the SDR Rendition
