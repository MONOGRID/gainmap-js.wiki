[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParameters

# Type Alias: DecodeParameters

> **DecodeParameters** = `object` & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/decode/types.ts:27](https://github.com/MONOGRID/gainmap-js/blob/efe9079becfba3be19b0ffecfc0e12627277bbbc/src/decode/types.ts#L27)

## Type Declaration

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
