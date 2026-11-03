[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeParametersWithRenderer

# Type Alias: DecodeParametersWithRenderer\<TRenderer\>

> **DecodeParametersWithRenderer**\<`TRenderer`\> = `object` & [`DecodeParameters`](../wiki/decode.TypeAlias.DecodeParameters) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/decode/shared/types.ts:39](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/shared/types.ts#L39)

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
