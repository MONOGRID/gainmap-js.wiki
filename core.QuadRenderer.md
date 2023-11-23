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
- [disposeOnDemandRenderer](../wiki/core.QuadRenderer#disposeondemandrenderer)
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

[src/core/QuadRenderer.ts:141](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L141)

## Accessors

### colorSpace

• `get` **colorSpace**(): `ColorSpace`

#### Returns

`ColorSpace`

#### Defined in

[src/core/QuadRenderer.ts:369](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L369)

___

### height

• `get` **height**(): `number`

Height of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:339](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L339)

• `set` **height**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:340](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L340)

___

### material

• `get` **material**(): `TMaterial`

The `Material` used.

#### Returns

`TMaterial`

#### Defined in

[src/core/QuadRenderer.ts:364](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L364)

___

### renderTarget

• `get` **renderTarget**(): `WebGLRenderTarget`\<`Texture`\>

The `WebGLRenderTarget` used.

#### Returns

`WebGLRenderTarget`\<`Texture`\>

#### Defined in

[src/core/QuadRenderer.ts:353](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L353)

• `set` **renderTarget**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `WebGLRenderTarget`\<`Texture`\> |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:354](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L354)

___

### renderer

• `get` **renderer**(): `WebGLRenderer`

The renderer used

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:348](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L348)

___

### type

• `get` **type**(): `TType`

#### Returns

`TType`

#### Defined in

[src/core/QuadRenderer.ts:368](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L368)

___

### width

• `get` **width**(): `number`

Width of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:330](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L330)

• `set` **width**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:331](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L331)

## Methods

### dispose

▸ **dispose**(`disposeRenderTarget?`): `void`

Will dispose of **all** assets used by this renderer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `disposeRenderTarget?` | `boolean` | will dispose of the renderTarget which will not be usable later set this to true if you passed the `renderTarget.texture` to a `PMREMGenerator` or are otherwise done with it. |

#### Returns

`void`

**`Example`**

```js
const loader = new HDRJPGLoader(renderer)
const result = await loader.loadAsync('gainmap.jpeg')
const mesh = new Mesh(geometry, new MeshBasicMaterial({ map: result.renderTarget.texture }) )
// DO NOT dispose the renderTarget here,
// it is used directly in the material
result.dispose()
```

**`Example`**

```js
const loader = new HDRJPGLoader(renderer)
const pmremGenerator = new PMREMGenerator( renderer );
const result = await loader.loadAsync('gainmap.jpeg')
const envMap = pmremGenerator.fromEquirectangular(result.renderTarget.texture)
const mesh = new Mesh(geometry, new MeshStandardMaterial({ envMap }) )
// renderTarget can be disposed here
// because it was used to generate a PMREM texture
result.dispose(true)
```

#### Defined in

[src/core/QuadRenderer.ts:305](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L305)

___

### disposeOnDemandRenderer

▸ **disposeOnDemandRenderer**(): `void`

If using a disposable renderer, it will dispose it.

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:267](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L267)

___

### render

▸ **render**(): `void`

Renders the input texture using the specified material

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:217](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L217)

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

[src/core/QuadRenderer.ts:234](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L234)

___

### toDataTexture

▸ **toDataTexture**(): `DataTexture`

Performs a readPixel operation in the renderTarget
and returns a DataTexture containing the read data

#### Returns

`DataTexture`

#### Defined in

[src/core/QuadRenderer.ts:247](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L247)

___

### instantiateRenderer

▸ **instantiateRenderer**(): `WebGLRenderer`

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:204](https://github.com/MONOGRID/gainmap-js/blob/43cab7a/src/core/QuadRenderer.ts#L204)
