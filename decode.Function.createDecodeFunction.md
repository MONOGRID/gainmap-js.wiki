[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createDecodeFunction

# Function: createDecodeFunction()

> **createDecodeFunction**\<`TRenderer`, `TQuadRenderer`, `TMaterial`\>(`config`): (`params`) => `TQuadRenderer`

Defined in: [src/decode/shared/decode.ts:31](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/shared/decode.ts#L31)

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

(`params`) => `TQuadRenderer`
