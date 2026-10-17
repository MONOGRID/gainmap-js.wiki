[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / DecodeConfig

# Interface: DecodeConfig\<TRenderer, TQuadRenderer, TMaterial\>

Defined in: [src/decode/shared/decode.ts:13](https://github.com/MONOGRID/gainmap-js/blob/bfbe2efe99f483c7de571cb51146e293ca378dd0/src/decode/shared/decode.ts#L13)

Configuration for decode function

## Type Parameters

### TRenderer

`TRenderer` *extends* [`Constructor`](../wiki/core.TypeAlias.Constructor)

### TQuadRenderer

`TQuadRenderer`

### TMaterial

`TMaterial`

## Properties

### createMaterial()

> **createMaterial**: (`params`) => `TMaterial`

Defined in: [src/decode/shared/decode.ts:15](https://github.com/MONOGRID/gainmap-js/blob/bfbe2efe99f483c7de571cb51146e293ca378dd0/src/decode/shared/decode.ts#L15)

#### Parameters

##### params

[`DecodeParametersWithRenderer`](../wiki/decode.TypeAlias.DecodeParametersWithRenderer)\<`InstanceType`\<`TRenderer`\>\>

#### Returns

`TMaterial`

***

### createQuadRenderer()

> **createQuadRenderer**: (`params`) => `TQuadRenderer`

Defined in: [src/decode/shared/decode.ts:16](https://github.com/MONOGRID/gainmap-js/blob/bfbe2efe99f483c7de571cb51146e293ca378dd0/src/decode/shared/decode.ts#L16)

#### Parameters

##### params

###### colorSpace

`"srgb-linear"`

###### height

`number`

###### material

`TMaterial`

###### renderer

`InstanceType`\<`TRenderer`\>

###### renderTargetOptions?

[`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

###### type

`1016`

###### width

`number`

#### Returns

`TQuadRenderer`

***

### renderer

> **renderer**: `TRenderer`

Defined in: [src/decode/shared/decode.ts:14](https://github.com/MONOGRID/gainmap-js/blob/bfbe2efe99f483c7de571cb51146e293ca378dd0/src/decode/shared/decode.ts#L14)
