[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParametersWithRenderer

# Type Alias: DecodeParametersWithRenderer\<TRenderer\>

> **DecodeParametersWithRenderer**\<`TRenderer`\> = `object` & [`DecodeParameters`](../wiki/decode.TypeAlias.DecodeParameters) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/decode/shared/types.ts:39](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/decode/shared/types.ts#L39)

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
