[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParametersWithRenderer

# Type Alias: DecodeParametersWithRenderer\<TRenderer\>

> **DecodeParametersWithRenderer**\<`TRenderer`\> = `object` & [`DecodeParameters`](../wiki/decode.TypeAlias.DecodeParameters) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/decode/shared/types.ts:39](https://github.com/MONOGRID/gainmap-js/blob/892af77a3693512b39f733a66dd12ddd08779f42/src/decode/shared/types.ts#L39)

Parameters for decode function

## Type Parameters

### TRenderer

`TRenderer`

## Type Declaration

### renderer

> **renderer**: `TRenderer`

The renderer used to decode the GainMap

### renderTargetOptions?

> `optional` **renderTargetOptions?**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Options to use when creating the output renderTarget
