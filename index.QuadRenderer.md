# Class: QuadRenderer\<TType, TMaterial\>

[index](../wiki/index).QuadRenderer

Utility structure used for rendering a texture with a material

## Type parameters

| Name | Type |
| :------ | :------ |
| `TType` | extends `TextureDataType` |
| `TMaterial` | extends `Material` |

## Table of contents

### Constructors

- [constructor](../wiki/index.QuadRenderer#constructor)

### Accessors

- [colorSpace](../wiki/index.QuadRenderer#colorspace)
- [height](../wiki/index.QuadRenderer#height)
- [material](../wiki/index.QuadRenderer#material)
- [renderTarget](../wiki/index.QuadRenderer#rendertarget)
- [renderer](../wiki/index.QuadRenderer#renderer)
- [type](../wiki/index.QuadRenderer#type)
- [width](../wiki/index.QuadRenderer#width)

### Methods

- [dispose](../wiki/index.QuadRenderer#dispose)
- [render](../wiki/index.QuadRenderer#render)
- [toArray](../wiki/index.QuadRenderer#toarray)
- [toDataTexture](../wiki/index.QuadRenderer#todatatexture)
- [instantiateRenderer](../wiki/index.QuadRenderer#instantiaterenderer)

## Constructors

### constructor

• **new QuadRenderer**\<`TType`, `TMaterial`\>(`width`, `height`, `type`, `colorSpace`, `material`, `renderer?`): [`QuadRenderer`](../wiki/index.QuadRenderer)\<`TType`, `TMaterial`\>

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

[`QuadRenderer`](../wiki/index.QuadRenderer)\<`TType`, `TMaterial`\>

#### Defined in

[src/utils/QuadRenderer.ts:63](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L63)

## Accessors

### colorSpace

• `get` **colorSpace**(): `ColorSpace`

#### Returns

`ColorSpace`

#### Defined in

[src/utils/QuadRenderer.ts:241](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L241)

___

### height

• `get` **height**(): `number`

Height of the texture

#### Returns

`number`

#### Defined in

[src/utils/QuadRenderer.ts:211](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L211)

• `set` **height**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:212](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L212)

___

### material

• `get` **material**(): `TMaterial`

The `Material` used.

#### Returns

`TMaterial`

#### Defined in

[src/utils/QuadRenderer.ts:236](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L236)

___

### renderTarget

• `get` **renderTarget**(): `WebGLRenderTarget`\<`Texture`\>

The `WebGLRenderTarget` used.

#### Returns

`WebGLRenderTarget`\<`Texture`\>

#### Defined in

[src/utils/QuadRenderer.ts:225](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L225)

• `set` **renderTarget**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `WebGLRenderTarget`\<`Texture`\> |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:226](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L226)

___

### renderer

• `get` **renderer**(): `WebGLRenderer`

The renderer used

#### Returns

`WebGLRenderer`

#### Defined in

[src/utils/QuadRenderer.ts:220](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L220)

___

### type

• `get` **type**(): `TType`

#### Returns

`TType`

#### Defined in

[src/utils/QuadRenderer.ts:240](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L240)

___

### width

• `get` **width**(): `number`

Width of the texture

#### Returns

`number`

#### Defined in

[src/utils/QuadRenderer.ts:202](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L202)

• `set` **width**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:203](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L203)

## Methods

### dispose

▸ **dispose**(): `void`

If using a disposable renderer, it will dispose it.

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:191](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L191)

___

### render

▸ **render**(): `void`

Renders the input texture using the specified material

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:124](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L124)

___

### toArray

▸ **toArray**(): [`TextureDataTypeToBufferType`](../wiki/index#texturedatatypetobuffertype)\<`TType`\>

Obtains a Buffer containing the rendered texture.

#### Returns

[`TextureDataTypeToBufferType`](../wiki/index#texturedatatypetobuffertype)\<`TType`\>

#### Defined in

[src/utils/QuadRenderer.ts:140](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L140)

___

### toDataTexture

▸ **toDataTexture**(): `DataTexture`

#### Returns

`DataTexture`

#### Defined in

[src/utils/QuadRenderer.ts:171](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L171)

___

### instantiateRenderer

▸ **instantiateRenderer**(): `WebGLRenderer`

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`

#### Defined in

[src/utils/QuadRenderer.ts:111](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/utils/QuadRenderer.ts#L111)
