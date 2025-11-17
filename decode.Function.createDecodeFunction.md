[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createDecodeFunction

# Function: createDecodeFunction()

> **createDecodeFunction**\<`TRenderer`, `TQuadRenderer`, `TMaterial`\>(`config`): (`params`) => `TQuadRenderer`

Defined in: [src/decode/shared/decode.ts:31](https://github.com/MONOGRID/gainmap-js/blob/eab38114912297a5a1e2f22a5f4aa9439f631a63/src/decode/shared/decode.ts#L31)

Shared decode implementation factory
Creates a decode function that prepares a QuadRenderer with the given parameters

## Type Parameters

### TRenderer

`TRenderer` *extends* [`Constructor`](../wiki/core.TypeAlias.Constructor)

### TQuadRenderer

`TQuadRenderer`

### TMaterial

`TMaterial`

## Parameters

### config

[`DecodeConfig`](../wiki/decode.Interface.DecodeConfig)\<`TRenderer`, `TQuadRenderer`, `TMaterial`\>

## Returns

> (`params`): `TQuadRenderer`

### Parameters

#### params

[`DecodeParametersWithRenderer`](../wiki/decode.TypeAlias.DecodeParametersWithRenderer)\<`InstanceType`\<`TRenderer`\>\>

### Returns

`TQuadRenderer`
