[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createDecodeFunction

# Function: createDecodeFunction()

> **createDecodeFunction**\<`TRenderer`, `TQuadRenderer`, `TMaterial`\>(`config`): (`params`) => `TQuadRenderer`

Defined in: [src/decode/shared/decode.ts:31](https://github.com/MONOGRID/gainmap-js/blob/6570966b3c16dc86d68a1f9848d7683bbef9e206/src/decode/shared/decode.ts#L31)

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
