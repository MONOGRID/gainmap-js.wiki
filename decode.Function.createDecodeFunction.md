[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createDecodeFunction

# Function: createDecodeFunction()

> **createDecodeFunction**\<`TRenderer`, `TQuadRenderer`, `TMaterial`\>(`config`): (`params`) => `TQuadRenderer`

Defined in: [src/decode/shared/decode.ts:31](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/decode/shared/decode.ts#L31)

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
