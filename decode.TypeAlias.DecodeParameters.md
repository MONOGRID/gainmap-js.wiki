[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParameters

# Type Alias: DecodeParameters

> **DecodeParameters**: `object` & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

## Type declaration

### gainMap

> **gainMap**: `Texture`

An Texture containing the GainMap recovery image

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Options to use when creating the output renderTarget

### renderer?

> `optional` **renderer**: `WebGLRenderer`

WebGLRenderer used to decode the GainMap

### sdr

> **sdr**: `Texture`

An Texture containing the SDR Rendition

## Defined in

[src/decode/types.ts:27](https://github.com/MONOGRID/gainmap-js/blob/466917b6b04cdb679f3f7049001334a7d8946a4a/src/decode/types.ts#L27)
