[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / LoaderBaseConfig

# Interface: LoaderBaseConfig\<TRenderer, TQuadRenderer, TMaterial\>

Defined in: [src/decode/shared/Loader.ts:16](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L16)

Configuration for the loader base class

## Type Parameters

### TRenderer

`TRenderer`

### TQuadRenderer

`TQuadRenderer`

### TMaterial

`TMaterial`

## Properties

### createMaterial

> **createMaterial**: (`params`) => `TMaterial`

Defined in: [src/decode/shared/Loader.ts:19](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L19)

#### Parameters

##### params

[`DecodeParameters`](../wiki/decode.TypeAlias.DecodeParameters)

#### Returns

`TMaterial`

***

### createQuadRenderer

> **createQuadRenderer**: (`params`) => `TQuadRenderer`

Defined in: [src/decode/shared/Loader.ts:20](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L20)

#### Parameters

##### params

###### colorSpace

`"srgb-linear"`

###### height

`number`

###### material

`TMaterial`

###### renderer?

`TRenderer`

###### renderTargetOptions?

[`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

###### type

`1016`

###### width

`number`

#### Returns

`TQuadRenderer`

***

### renderer?

> `optional` **renderer?**: `TRenderer`

Defined in: [src/decode/shared/Loader.ts:17](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L17)

***

### renderTargetOptions?

> `optional` **renderTargetOptions?**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Defined in: [src/decode/shared/Loader.ts:18](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L18)
