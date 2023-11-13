# Class: QuadRenderer\<TType, TMaterial\>

[decode](../wiki/decode).QuadRenderer

Utility structure used for rendering a texture with a material

## Type parameters

| Name | Type |
| :------ | :------ |
| `TType` | extends `TextureDataType` |
| `TMaterial` | extends `Material` |

## Table of contents

### Constructors

- [constructor](../wiki/decode.QuadRenderer#constructor)

### Accessors

- [colorSpace](../wiki/decode.QuadRenderer#colorspace)
- [height](../wiki/decode.QuadRenderer#height)
- [material](../wiki/decode.QuadRenderer#material)
- [renderTarget](../wiki/decode.QuadRenderer#rendertarget)
- [renderer](../wiki/decode.QuadRenderer#renderer)
- [type](../wiki/decode.QuadRenderer#type)
- [width](../wiki/decode.QuadRenderer#width)

### Methods

- [dispose](../wiki/decode.QuadRenderer#dispose)
- [render](../wiki/decode.QuadRenderer#render)
- [toArray](../wiki/decode.QuadRenderer#toarray)
- [toDataTexture](../wiki/decode.QuadRenderer#todatatexture)
- [instantiateRenderer](../wiki/decode.QuadRenderer#instantiaterenderer)

## Constructors

### constructor

• **new QuadRenderer**\<`TType`, `TMaterial`\>(`width`, `height`, `type`, `colorSpace`, `material`, `renderer?`): [`QuadRenderer`](../wiki/decode.QuadRenderer)\<`TType`, `TMaterial`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TType` | extends `TextureDataType` |
| `TMaterial` | extends `Material` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `width` | `number` |
| `height` | `number` |
| `type` | `TType` |
| `colorSpace` | `ColorSpace` |
| `material` | `TMaterial` |
| `renderer?` | `WebGLRenderer` |

#### Returns

[`QuadRenderer`](../wiki/decode.QuadRenderer)\<`TType`, `TMaterial`\>

#### Defined in

[src/core/QuadRenderer.ts:63](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L63)

## Accessors

### colorSpace

• `get` **colorSpace**(): `ColorSpace`

#### Returns

`ColorSpace`

#### Defined in

[src/core/QuadRenderer.ts:241](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L241)

___

### height

• `get` **height**(): `number`

Height of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:211](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L211)

• `set` **height**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:212](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L212)

___

### material

• `get` **material**(): `TMaterial`

The `Material` used.

#### Returns

`TMaterial`

#### Defined in

[src/core/QuadRenderer.ts:236](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L236)

___

### renderTarget

• `get` **renderTarget**(): `WebGLRenderTarget`\<`Texture`\>

The `WebGLRenderTarget` used.

#### Returns

`WebGLRenderTarget`\<`Texture`\>

#### Defined in

[src/core/QuadRenderer.ts:225](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L225)

• `set` **renderTarget**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `WebGLRenderTarget`\<`Texture`\> |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:226](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L226)

___

### renderer

• `get` **renderer**(): `WebGLRenderer`

The renderer used

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:220](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L220)

___

### type

• `get` **type**(): `TType`

#### Returns

`TType`

#### Defined in

[src/core/QuadRenderer.ts:240](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L240)

___

### width

• `get` **width**(): `number`

Width of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:202](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L202)

• `set` **width**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:203](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L203)

## Methods

### dispose

▸ **dispose**(): `void`

If using a disposable renderer, it will dispose it.

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:191](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L191)

___

### render

▸ **render**(): `void`

Renders the input texture using the specified material

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:124](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L124)

___

### toArray

▸ **toArray**(): [`TextureDataTypeToBufferType`](../wiki/decode#texturedatatypetobuffertype)\<`TType`\>

Obtains a Buffer containing the rendered texture.

#### Returns

[`TextureDataTypeToBufferType`](../wiki/decode#texturedatatypetobuffertype)\<`TType`\>

#### Defined in

[src/core/QuadRenderer.ts:140](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L140)

___

### toDataTexture

▸ **toDataTexture**(): `DataTexture`

#### Returns

`DataTexture`

#### Defined in

[src/core/QuadRenderer.ts:171](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L171)

___

### instantiateRenderer

▸ **instantiateRenderer**(): `WebGLRenderer`

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:111](https://github.com/MONOGRID/gainmap-js/blob/3ad16f9/src/core/QuadRenderer.ts#L111)
