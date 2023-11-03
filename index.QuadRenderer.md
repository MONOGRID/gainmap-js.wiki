# Class: QuadRenderer<TType, TMaterial\>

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

- [height](../wiki/index.QuadRenderer#height)
- [material](../wiki/index.QuadRenderer#material)
- [renderTarget](../wiki/index.QuadRenderer#rendertarget)
- [renderer](../wiki/index.QuadRenderer#renderer)
- [width](../wiki/index.QuadRenderer#width)

### Methods

- [dispose](../wiki/index.QuadRenderer#dispose)
- [render](../wiki/index.QuadRenderer#render)
- [toArray](../wiki/index.QuadRenderer#toarray)
- [instantiateRenderer](../wiki/index.QuadRenderer#instantiaterenderer)

## Constructors

### constructor

• **new QuadRenderer**<`TType`, `TMaterial`\>(`width`, `height`, `type`, `colorSpace`, `material`, `renderer?`)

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

#### Defined in

[src/utils/QuadRenderer.ts:59](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L59)

## Accessors

### height

• `get` **height**(): `number`

Height of the texture

#### Returns

`number`

#### Defined in

[src/utils/QuadRenderer.ts:186](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L186)

• `set` **height**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:187](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L187)

___

### material

• `get` **material**(): `TMaterial`

The `Material` used.

#### Returns

`TMaterial`

#### Defined in

[src/utils/QuadRenderer.ts:211](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L211)

___

### renderTarget

• `get` **renderTarget**(): `WebGLRenderTarget`<`Texture`\>

The `WebGLRenderTarget` used.

#### Returns

`WebGLRenderTarget`<`Texture`\>

#### Defined in

[src/utils/QuadRenderer.ts:200](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L200)

• `set` **renderTarget**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `WebGLRenderTarget`<`Texture`\> |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:201](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L201)

___

### renderer

• `get` **renderer**(): `WebGLRenderer`

The renderer used

#### Returns

`WebGLRenderer`

#### Defined in

[src/utils/QuadRenderer.ts:195](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L195)

___

### width

• `get` **width**(): `number`

Width of the texture

#### Returns

`number`

#### Defined in

[src/utils/QuadRenderer.ts:177](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L177)

• `set` **width**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:178](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L178)

## Methods

### dispose

▸ **dispose**(): `void`

If using a disposable renderer, it will dispose it.

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:166](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L166)

___

### render

▸ **render**(): `void`

Renders the input texture using the specified material

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:116](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L116)

___

### toArray

▸ **toArray**(): [`TextureDataTypeToBufferType`](../wiki/index#texturedatatypetobuffertype)<`TType`\>

Obtains a Buffer containing the rendered texture.

#### Returns

[`TextureDataTypeToBufferType`](../wiki/index#texturedatatypetobuffertype)<`TType`\>

#### Defined in

[src/utils/QuadRenderer.ts:132](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L132)

___

### instantiateRenderer

▸ `Static` **instantiateRenderer**(): `WebGLRenderer`

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`

#### Defined in

[src/utils/QuadRenderer.ts:103](https://github.com/MONOGRID/gainmap-js/blob/60d58dc/src/utils/QuadRenderer.ts#L103)
