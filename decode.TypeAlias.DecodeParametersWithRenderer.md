[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParametersWithRenderer

# Type Alias: DecodeParametersWithRenderer\<TRenderer\>

> **DecodeParametersWithRenderer**\<`TRenderer`\> = `object` & [`DecodeParameters`](../wiki/decode.TypeAlias.DecodeParameters) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/decode/shared/types.ts:39](https://github.com/MONOGRID/gainmap-js/blob/a0e1c8167e4c1a1c1b4ed4a1519ecf69cd04a916/src/decode/shared/types.ts#L39)

Parameters for decode function

## Type Declaration

### renderer

> **renderer**: `TRenderer`

The renderer used to decode the GainMap

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Options to use when creating the output renderTarget

## Type Parameters

### TRenderer

`TRenderer`
