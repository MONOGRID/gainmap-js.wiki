[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / QuadRenderer

# ~~Class: QuadRenderer\<TType, TMaterial\>~~

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:96](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L96)

Utility class used for rendering a texture with a material (WebGPU version)

## Deprecated

Will be removed in v4.0.0. The WebGPU decode now happens in [GainMapNode](../wiki/decode.webgpu.Class.GainMapNode), use [HDRJPGNodeLoader](../wiki/decode.webgpu.Class.HDRJPGNodeLoader), [GainMapNodeLoader](../wiki/decode.webgpu.Class.GainMapNodeLoader) or [gainMapNode](../wiki/decode.webgpu.Function.gainMapNode), see the [migration guide](https://github.com/MONOGRID/gainmap-js#migrating-to-v400).

## Type Parameters

### TType

`TType` *extends* `TextureDataType`

### TMaterial

`TMaterial` *extends* `Material`

## Constructors

### Constructor

> **new QuadRenderer**\<`TType`, `TMaterial`\>(`options`): `QuadRenderer`\<`TType`, `TMaterial`\>

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:114](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L114)

Constructs a new QuadRenderer

#### Parameters

##### options

[`QuadRendererOptions`](../wiki/decode.webgpu.TypeAlias.QuadRendererOptions)\<`TType`, `TMaterial`\>

Parameters for this QuadRenderer

#### Returns

`QuadRenderer`\<`TType`, `TMaterial`\>

## Accessors

### ~~colorSpace~~

#### Get Signature

> **get** **colorSpace**(): `ColorSpace`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:350](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L350)

##### Returns

`ColorSpace`

***

### ~~height~~

#### Get Signature

> **get** **height**(): `number`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:321](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L321)

Height of the texture

##### Returns

`number`

#### Set Signature

> **set** **height**(`value`): `void`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:322](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L322)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### ~~material~~

#### Get Signature

> **get** **material**(): `TMaterial`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:345](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L345)

The `Material` used.

##### Returns

`TMaterial`

***

### ~~renderer~~

#### Get Signature

> **get** **renderer**(): `WebGPURenderer`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:330](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L330)

The renderer used

##### Returns

`WebGPURenderer`

***

### ~~renderTarget~~

#### Get Signature

> **get** **renderTarget**(): `RenderTarget`\<`Texture`\<`unknown`, `TextureEventMap`\>, `RenderTargetEventMap`\>

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:335](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L335)

The `RenderTarget` used.

##### Returns

`RenderTarget`\<`Texture`\<`unknown`, `TextureEventMap`\>, `RenderTargetEventMap`\>

#### Set Signature

> **set** **renderTarget**(`value`): `void`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:336](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L336)

##### Parameters

###### value

`RenderTarget`

##### Returns

`void`

***

### ~~type~~

#### Get Signature

> **get** **type**(): `TType`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:349](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L349)

##### Returns

`TType`

***

### ~~width~~

#### Get Signature

> **get** **width**(): `number`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:312](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L312)

Width of the texture

##### Returns

`number`

#### Set Signature

> **set** **width**(`value`): `void`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:313](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L313)

##### Parameters

###### value

`number`

##### Returns

`void`

## Methods

### ~~dispose()~~

> **dispose**(`disposeRenderTarget?`): `void`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:288](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L288)

Will dispose of **all** assets used by this renderer.

#### Parameters

##### disposeRenderTarget?

`boolean`

will dispose of the renderTarget which will not be usable later
set this to true if you passed the `renderTarget.texture` to a `PMREMGenerator`
or are otherwise done with it.

#### Returns

`void`

#### Examples

```js
const loader = new HDRJPGLoader(renderer)
const result = await loader.loadAsync('gainmap.jpeg')
const mesh = new Mesh(geometry, new MeshBasicMaterial({ map: result.renderTarget.texture }) )
// DO NOT dispose the renderTarget here,
// it is used directly in the material
result.dispose()
```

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

***

### ~~disposeOnDemandRenderer()~~

> **disposeOnDemandRenderer**(): `void`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:251](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L251)

If using a disposable renderer, it will dispose it.

#### Returns

`void`

***

### ~~render()~~

> **render**(): `Promise`\<`void`\>

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:177](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L177)

Renders the input texture using the specified material

#### Returns

`Promise`\<`void`\>

***

### ~~toArray()~~

> **toArray**(): `Promise`\<[`TextureDataTypeToBufferType`](../wiki/decode.webgpu.TypeAlias.TextureDataTypeToBufferType)\<`TType`\>\>

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:197](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L197)

Obtains a Buffer containing the rendered texture.

#### Returns

`Promise`\<[`TextureDataTypeToBufferType`](../wiki/decode.webgpu.TypeAlias.TextureDataTypeToBufferType)\<`TType`\>\>

a TypedArray containing RGBA values from this renderer

#### Throws

Error if the browser cannot read pixels from this RenderTarget type.

***

### ~~toDataTexture()~~

> **toDataTexture**(`options?`): `Promise`\<`DataTexture`\>

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:223](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L223)

Performs a readPixel operation in the renderTarget
and returns a DataTexture containing the read data

#### Parameters

##### options?

[`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

options

#### Returns

`Promise`\<`DataTexture`\>

***

### ~~instantiateRenderer()~~

> `static` **instantiateRenderer**(): `WebGPURenderer`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:168](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/core/QuadRenderer.ts#L168)

Instantiates a temporary renderer

#### Returns

`WebGPURenderer`
