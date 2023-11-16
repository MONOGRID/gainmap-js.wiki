# Class: QuadRenderer\<TType, TMaterial\>

[core](../wiki/core).QuadRenderer

Utility class used for rendering a texture with a material

## Type parameters

| Name | Type |
| :------ | :------ |
| `TType` | extends `TextureDataType` |
| `TMaterial` | extends `Material` |

## Table of contents

### Constructors

- [constructor](../wiki/core.QuadRenderer#constructor)

### Accessors

- [colorSpace](../wiki/core.QuadRenderer#colorspace)
- [height](../wiki/core.QuadRenderer#height)
- [material](../wiki/core.QuadRenderer#material)
- [renderTarget](../wiki/core.QuadRenderer#rendertarget)
- [renderer](../wiki/core.QuadRenderer#renderer)
- [type](../wiki/core.QuadRenderer#type)
- [width](../wiki/core.QuadRenderer#width)

### Methods

- [dispose](../wiki/core.QuadRenderer#dispose)
- [render](../wiki/core.QuadRenderer#render)
- [toArray](../wiki/core.QuadRenderer#toarray)
- [toDataTexture](../wiki/core.QuadRenderer#todatatexture)
- [instantiateRenderer](../wiki/core.QuadRenderer#instantiaterenderer)

## Constructors

### constructor

• **new QuadRenderer**\<`TType`, `TMaterial`\>(`width`, `height`, `type`, `colorSpace`, `material`, `renderer?`): [`QuadRenderer`](../wiki/core.QuadRenderer)\<`TType`, `TMaterial`\>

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

[`QuadRenderer`](../wiki/core.QuadRenderer)\<`TType`, `TMaterial`\>

#### Defined in

[src/core/QuadRenderer.ts:139](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L139)

## Accessors

### colorSpace

• `get` **colorSpace**(): `ColorSpace`

#### Returns

`ColorSpace`

#### Defined in

[src/core/QuadRenderer.ts:309](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L309)

___

### height

• `get` **height**(): `number`

Height of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:279](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L279)

• `set` **height**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:280](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L280)

___

### material

• `get` **material**(): `TMaterial`

The `Material` used.

#### Returns

`TMaterial`

#### Defined in

[src/core/QuadRenderer.ts:304](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L304)

___

### renderTarget

• `get` **renderTarget**(): `WebGLRenderTarget`\<`Texture`\>

The `WebGLRenderTarget` used.

#### Returns

`WebGLRenderTarget`\<`Texture`\>

#### Defined in

[src/core/QuadRenderer.ts:293](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L293)

• `set` **renderTarget**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `WebGLRenderTarget`\<`Texture`\> |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:294](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L294)

___

### renderer

• `get` **renderer**(): `WebGLRenderer`

The renderer used

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:288](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L288)

___

### type

• `get` **type**(): `TType`

#### Returns

`TType`

#### Defined in

[src/core/QuadRenderer.ts:308](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L308)

___

### width

• `get` **width**(): `number`

Width of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:270](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L270)

• `set` **width**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:271](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L271)

## Methods

### dispose

▸ **dispose**(): `void`

If using a disposable renderer, it will dispose it.

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:259](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L259)

___

### render

▸ **render**(): `void`

Renders the input texture using the specified material

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:215](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L215)

___

### toArray

▸ **toArray**(): [`TextureDataTypeToBufferType`](../wiki/core#texturedatatypetobuffertype)\<`TType`\>

Obtains a Buffer containing the rendered texture.

#### Returns

[`TextureDataTypeToBufferType`](../wiki/core#texturedatatypetobuffertype)\<`TType`\>

a TypedArray containing RGBA values from this renderer

**`Throws`**

Error if the browser cannot read pixels from this RenderTarget type.

#### Defined in

[src/core/QuadRenderer.ts:232](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L232)

___

### toDataTexture

▸ **toDataTexture**(): `DataTexture`

#### Returns

`DataTexture`

#### Defined in

[src/core/QuadRenderer.ts:239](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L239)

___

### instantiateRenderer

▸ **instantiateRenderer**(): `WebGLRenderer`

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:202](https://github.com/MONOGRID/gainmap-js/blob/12867f9/src/core/QuadRenderer.ts#L202)
