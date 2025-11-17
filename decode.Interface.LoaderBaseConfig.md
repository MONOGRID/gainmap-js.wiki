[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / LoaderBaseConfig

# Interface: LoaderBaseConfig\<TRenderer, TQuadRenderer, TMaterial\>

Defined in: [src/decode/shared/Loader.ts:23](https://github.com/MONOGRID/gainmap-js/blob/e85f31e3e8a48eed0e46790807de978c096ff338/src/decode/shared/Loader.ts#L23)

Configuration for the loader base class

## Type Parameters

### TRenderer

`TRenderer`

### TQuadRenderer

`TQuadRenderer`

### TMaterial

`TMaterial`

## Properties

### createMaterial()

> **createMaterial**: (`params`) => `TMaterial`

Defined in: [src/decode/shared/Loader.ts:26](https://github.com/MONOGRID/gainmap-js/blob/e85f31e3e8a48eed0e46790807de978c096ff338/src/decode/shared/Loader.ts#L26)

#### Parameters

##### params

[`DecodeParameters`](../wiki/decode.TypeAlias.DecodeParameters)

#### Returns

`TMaterial`

***

### createQuadRenderer()

> **createQuadRenderer**: (`params`) => `TQuadRenderer`

Defined in: [src/decode/shared/Loader.ts:27](https://github.com/MONOGRID/gainmap-js/blob/e85f31e3e8a48eed0e46790807de978c096ff338/src/decode/shared/Loader.ts#L27)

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

> `optional` **renderer**: `TRenderer`

Defined in: [src/decode/shared/Loader.ts:24](https://github.com/MONOGRID/gainmap-js/blob/e85f31e3e8a48eed0e46790807de978c096ff338/src/decode/shared/Loader.ts#L24)

***

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Defined in: [src/decode/shared/Loader.ts:25](https://github.com/MONOGRID/gainmap-js/blob/e85f31e3e8a48eed0e46790807de978c096ff338/src/decode/shared/Loader.ts#L25)
