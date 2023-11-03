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

[src/utils/QuadRenderer.ts:59](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L59)

## Accessors

### height

• `get` **height**(): `number`

Height of the texture

#### Returns

`number`

#### Defined in

[src/utils/QuadRenderer.ts:189](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L189)

• `set` **height**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:190](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L190)

___

### material

• `get` **material**(): `TMaterial`

The `Material` used.

#### Returns

`TMaterial`

#### Defined in

[src/utils/QuadRenderer.ts:214](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L214)

___

### renderTarget

• `get` **renderTarget**(): `WebGLRenderTarget`<`Texture`\>

The `WebGLRenderTarget` used.

#### Returns

`WebGLRenderTarget`<`Texture`\>

#### Defined in

[src/utils/QuadRenderer.ts:203](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L203)

• `set` **renderTarget**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `WebGLRenderTarget`<`Texture`\> |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:204](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L204)

___

### renderer

• `get` **renderer**(): `WebGLRenderer`

The renderer used

#### Returns

`WebGLRenderer`

#### Defined in

[src/utils/QuadRenderer.ts:198](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L198)

___

### width

• `get` **width**(): `number`

Width of the texture

#### Returns

`number`

#### Defined in

[src/utils/QuadRenderer.ts:180](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L180)

• `set` **width**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:181](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L181)

## Methods

### dispose

▸ **dispose**(): `void`

If using a disposable renderer, it will dispose it.

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:169](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L169)

___

### render

▸ **render**(): `void`

Renders the input texture using the specified material

#### Returns

`void`

#### Defined in

[src/utils/QuadRenderer.ts:119](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L119)

___

### toArray

▸ **toArray**(): [`TextureDataTypeToBufferType`](../wiki/index#texturedatatypetobuffertype)<`TType`\>

Obtains a Buffer containing the rendered texture.

#### Returns

[`TextureDataTypeToBufferType`](../wiki/index#texturedatatypetobuffertype)<`TType`\>

#### Defined in

[src/utils/QuadRenderer.ts:135](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L135)

___

### instantiateRenderer

▸ `Static` **instantiateRenderer**(): `WebGLRenderer`

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`

#### Defined in

[src/utils/QuadRenderer.ts:103](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/utils/QuadRenderer.ts#L103)
