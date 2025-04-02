[@monogrid/gainmap-js](../wiki/modules) / [core](../wiki/core) / QuadRenderer

# Class: QuadRenderer\<TType, TMaterial\>

Defined in: [src/core/QuadRenderer.ts:147](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L147)

Utility class used for rendering a texture with a material

## Type Parameters

### TType

`TType` *extends* `TextureDataType`

### TMaterial

`TMaterial` *extends* `Material`

## Constructors

### Constructor

> **new QuadRenderer**\<`TType`, `TMaterial`\>(`options`): `QuadRenderer`\<`TType`, `TMaterial`\>

Defined in: [src/core/QuadRenderer.ts:165](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L165)

Constructs a new QuadRenderer

#### Parameters

##### options

[`QuadRendererOptions`](../wiki/core.TypeAlias.QuadRendererOptions)\<`TType`, `TMaterial`\>

Parameters for this QuadRenderer

#### Returns

`QuadRenderer`\<`TType`, `TMaterial`\>

## Accessors

### colorSpace

#### Get Signature

> **get** **colorSpace**(): `ColorSpace`

Defined in: [src/core/QuadRenderer.ts:408](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L408)

##### Returns

`ColorSpace`

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: [src/core/QuadRenderer.ts:378](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L378)

Height of the texture

##### Returns

`number`

#### Set Signature

> **set** **height**(`value`): `void`

Defined in: [src/core/QuadRenderer.ts:379](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L379)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### material

#### Get Signature

> **get** **material**(): `TMaterial`

Defined in: [src/core/QuadRenderer.ts:403](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L403)

The `Material` used.

##### Returns

`TMaterial`

***

### renderer

#### Get Signature

> **get** **renderer**(): `WebGLRenderer`

Defined in: [src/core/QuadRenderer.ts:387](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L387)

The renderer used

##### Returns

`WebGLRenderer`

***

### renderTarget

#### Get Signature

> **get** **renderTarget**(): `WebGLRenderTarget`\<`Texture`\>

Defined in: [src/core/QuadRenderer.ts:392](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L392)

The `WebGLRenderTarget` used.

##### Returns

`WebGLRenderTarget`\<`Texture`\>

#### Set Signature

> **set** **renderTarget**(`value`): `void`

Defined in: [src/core/QuadRenderer.ts:393](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L393)

##### Parameters

###### value

`WebGLRenderTarget`

##### Returns

`void`

***

### type

#### Get Signature

> **get** **type**(): `TType`

Defined in: [src/core/QuadRenderer.ts:407](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L407)

##### Returns

`TType`

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: [src/core/QuadRenderer.ts:369](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L369)

Width of the texture

##### Returns

`number`

#### Set Signature

> **set** **width**(`value`): `void`

Defined in: [src/core/QuadRenderer.ts:370](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L370)

##### Parameters

###### value

`number`

##### Returns

`void`

## Methods

### dispose()

> **dispose**(`disposeRenderTarget`?): `void`

Defined in: [src/core/QuadRenderer.ts:344](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L344)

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

### disposeOnDemandRenderer()

> **disposeOnDemandRenderer**(): `void`

Defined in: [src/core/QuadRenderer.ts:306](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L306)

If using a disposable renderer, it will dispose it.

#### Returns

`void`

***

### render()

> **render**(): `void`

Defined in: [src/core/QuadRenderer.ts:248](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L248)

Renders the input texture using the specified material

#### Returns

`void`

***

### toArray()

> **toArray**(): [`TextureDataTypeToBufferType`](../wiki/core.TypeAlias.TextureDataTypeToBufferType)\<`TType`\>

Defined in: [src/core/QuadRenderer.ts:265](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L265)

Obtains a Buffer containing the rendered texture.

#### Returns

[`TextureDataTypeToBufferType`](../wiki/core.TypeAlias.TextureDataTypeToBufferType)\<`TType`\>

a TypedArray containing RGBA values from this renderer

#### Throws

Error if the browser cannot read pixels from this RenderTarget type.

***

### toDataTexture()

> **toDataTexture**(`options`?): `DataTexture`

Defined in: [src/core/QuadRenderer.ts:279](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L279)

Performs a readPixel operation in the renderTarget
and returns a DataTexture containing the read data

#### Parameters

##### options?

[`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

options

#### Returns

`DataTexture`

***

### instantiateRenderer()

> `static` **instantiateRenderer**(): `WebGLRenderer`

Defined in: [src/core/QuadRenderer.ts:235](https://github.com/MONOGRID/gainmap-js/blob/fe719b9781d867b5f9487c0a13ba8eea6fac0335/src/core/QuadRenderer.ts#L235)

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`
