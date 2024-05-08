[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParameters

# Type alias: DecodeParameters

> **DecodeParameters**: `object` & [`GainmapDecodingParameters`](../wiki/decode.Type.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.Type.GainMapMetadata)

## Type declaration

### gainMap

> **gainMap**: `Texture`

An Texture containing the GainMap recovery image

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.Type.QuadRendererTextureOptions)

Options to use when creating the output renderTarget

### renderer?

> `optional` **renderer**: `WebGLRenderer`

WebGLRenderer used to decode the GainMap

### sdr

> **sdr**: `Texture`

An Texture containing the SDR Rendition

## Source

[src/decode/types.ts:27](https://github.com/MONOGRID/gainmap-js/blob/c82cc167d369b1fc7ec6cf4e30a7e110cf41ce6c/src/decode/types.ts#L27)
