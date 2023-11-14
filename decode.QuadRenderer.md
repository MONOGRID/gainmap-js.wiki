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

[src/core/QuadRenderer.ts:137](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L137)

## Accessors

### colorSpace

• `get` **colorSpace**(): `ColorSpace`

#### Returns

`ColorSpace`

#### Defined in

[src/core/QuadRenderer.ts:307](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L307)

___

### height

• `get` **height**(): `number`

Height of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:277](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L277)

• `set` **height**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:278](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L278)

___

### material

• `get` **material**(): `TMaterial`

The `Material` used.

#### Returns

`TMaterial`

#### Defined in

[src/core/QuadRenderer.ts:302](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L302)

___

### renderTarget

• `get` **renderTarget**(): `WebGLRenderTarget`\<`Texture`\>

The `WebGLRenderTarget` used.

#### Returns

`WebGLRenderTarget`\<`Texture`\>

#### Defined in

[src/core/QuadRenderer.ts:291](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L291)

• `set` **renderTarget**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `WebGLRenderTarget`\<`Texture`\> |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:292](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L292)

___

### renderer

• `get` **renderer**(): `WebGLRenderer`

The renderer used

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:286](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L286)

___

### type

• `get` **type**(): `TType`

#### Returns

`TType`

#### Defined in

[src/core/QuadRenderer.ts:306](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L306)

___

### width

• `get` **width**(): `number`

Width of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:268](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L268)

• `set` **width**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:269](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L269)

## Methods

### dispose

▸ **dispose**(): `void`

If using a disposable renderer, it will dispose it.

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:257](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L257)

___

### render

▸ **render**(): `void`

Renders the input texture using the specified material

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:213](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L213)

___

### toArray

▸ **toArray**(): [`TextureDataTypeToBufferType`](../wiki/decode#texturedatatypetobuffertype)\<`TType`\>

Obtains a Buffer containing the rendered texture.

#### Returns

[`TextureDataTypeToBufferType`](../wiki/decode#texturedatatypetobuffertype)\<`TType`\>

a TypedArray containing RGBA values from this renderer

**`Throws`**

Error if the browser cannot read pixels from this RenderTarget type.

#### Defined in

[src/core/QuadRenderer.ts:230](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L230)

___

### toDataTexture

▸ **toDataTexture**(): `DataTexture`

#### Returns

`DataTexture`

#### Defined in

[src/core/QuadRenderer.ts:237](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L237)

___

### instantiateRenderer

▸ **instantiateRenderer**(): `WebGLRenderer`

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:200](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/core/QuadRenderer.ts#L200)
