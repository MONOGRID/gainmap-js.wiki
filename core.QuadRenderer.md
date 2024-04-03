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

• **new QuadRenderer**\<`TType`, `TMaterial`\>(`options`): [`QuadRenderer`](../wiki/core.QuadRenderer)\<`TType`, `TMaterial`\>

Constructs a new QuadRenderer

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TType` | extends `TextureDataType` |
| `TMaterial` | extends `Material` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`QuadRendererOptions`](../wiki/core#quadrendereroptions)\<`TType`, `TMaterial`\> | Parameters for this QuadRenderer |

#### Returns

[`QuadRenderer`](../wiki/core.QuadRenderer)\<`TType`, `TMaterial`\>

#### Defined in

[src/core/QuadRenderer.ts:164](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L164)

## Accessors

### colorSpace

• `get` **colorSpace**(): `ColorSpace`

#### Returns

`ColorSpace`

#### Defined in

[src/core/QuadRenderer.ts:407](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L407)

___

### height

• `get` **height**(): `number`

Height of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:377](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L377)

• `set` **height**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:378](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L378)

___

### material

• `get` **material**(): `TMaterial`

The `Material` used.

#### Returns

`TMaterial`

#### Defined in

[src/core/QuadRenderer.ts:402](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L402)

___

### renderTarget

• `get` **renderTarget**(): `WebGLRenderTarget`\<`Texture`\>

The `WebGLRenderTarget` used.

#### Returns

`WebGLRenderTarget`\<`Texture`\>

#### Defined in

[src/core/QuadRenderer.ts:391](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L391)

• `set` **renderTarget**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `WebGLRenderTarget`\<`Texture`\> |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:392](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L392)

___

### renderer

• `get` **renderer**(): `WebGLRenderer`

The renderer used

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:386](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L386)

___

### type

• `get` **type**(): `TType`

#### Returns

`TType`

#### Defined in

[src/core/QuadRenderer.ts:406](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L406)

___

### width

• `get` **width**(): `number`

Width of the texture

#### Returns

`number`

#### Defined in

[src/core/QuadRenderer.ts:368](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L368)

• `set` **width**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:369](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L369)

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

[src/core/QuadRenderer.ts:343](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L343)

___

### disposeOnDemandRenderer

▸ **disposeOnDemandRenderer**(): `void`

If using a disposable renderer, it will dispose it.

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:305](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L305)

___

### render

▸ **render**(): `void`

Renders the input texture using the specified material

#### Returns

`void`

#### Defined in

[src/core/QuadRenderer.ts:247](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L247)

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

[src/core/QuadRenderer.ts:264](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L264)

___

### toDataTexture

▸ **toDataTexture**(`options?`): `DataTexture`

Performs a readPixel operation in the renderTarget
and returns a DataTexture containing the read data

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`QuadRendererTextureOptions`](../wiki/core#quadrenderertextureoptions) |

#### Returns

`DataTexture`

**`Params`**

options

#### Defined in

[src/core/QuadRenderer.ts:278](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L278)

___

### instantiateRenderer

▸ **instantiateRenderer**(): `WebGLRenderer`

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`

#### Defined in

[src/core/QuadRenderer.ts:234](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/core/QuadRenderer.ts#L234)
