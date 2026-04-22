[@monogrid/gainmap-js](../wiki/modules) / [core](../wiki/core) / QuadRenderer

# Class: QuadRenderer\<TType, TMaterial\>

Defined in: [src/core/QuadRenderer.ts:159](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L159)

Utility class used for rendering a texture with a material

## Type Parameters

### TType

`TType` *extends* `TextureDataType`

### TMaterial

`TMaterial` *extends* `Material`

## Constructors

### Constructor

> **new QuadRenderer**\<`TType`, `TMaterial`\>(`options`): `QuadRenderer`\<`TType`, `TMaterial`\>

Defined in: [src/core/QuadRenderer.ts:177](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L177)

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

Defined in: [src/core/QuadRenderer.ts:420](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L420)

##### Returns

`ColorSpace`

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: [src/core/QuadRenderer.ts:390](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L390)

Height of the texture

##### Returns

`number`

#### Set Signature

> **set** **height**(`value`): `void`

Defined in: [src/core/QuadRenderer.ts:391](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L391)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### material

#### Get Signature

> **get** **material**(): `TMaterial`

Defined in: [src/core/QuadRenderer.ts:415](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L415)

The `Material` used.

##### Returns

`TMaterial`

***

### renderer

#### Get Signature

> **get** **renderer**(): `WebGLRenderer`

Defined in: [src/core/QuadRenderer.ts:399](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L399)

The renderer used

##### Returns

`WebGLRenderer`

***

### renderTarget

#### Get Signature

> **get** **renderTarget**(): `WebGLRenderTarget`\<`Texture`\<[`TextureImageFormat`](../wiki/core.TypeAlias.TextureImageFormat), `TextureEventMap`\>\>

Defined in: [src/core/QuadRenderer.ts:404](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L404)

The `WebGLRenderTarget` used.

##### Returns

`WebGLRenderTarget`\<`Texture`\<[`TextureImageFormat`](../wiki/core.TypeAlias.TextureImageFormat), `TextureEventMap`\>\>

#### Set Signature

> **set** **renderTarget**(`value`): `void`

Defined in: [src/core/QuadRenderer.ts:405](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L405)

##### Parameters

###### value

`WebGLRenderTarget`\<`Texture`\<[`TextureImageFormat`](../wiki/core.TypeAlias.TextureImageFormat), `TextureEventMap`\>\>

##### Returns

`void`

***

### type

#### Get Signature

> **get** **type**(): `TType`

Defined in: [src/core/QuadRenderer.ts:419](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L419)

##### Returns

`TType`

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: [src/core/QuadRenderer.ts:381](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L381)

Width of the texture

##### Returns

`number`

#### Set Signature

> **set** **width**(`value`): `void`

Defined in: [src/core/QuadRenderer.ts:382](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L382)

##### Parameters

###### value

`number`

##### Returns

`void`

## Methods

### dispose()

> **dispose**(`disposeRenderTarget?`): `void`

Defined in: [src/core/QuadRenderer.ts:356](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L356)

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

Defined in: [src/core/QuadRenderer.ts:318](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L318)

If using a disposable renderer, it will dispose it.

#### Returns

`void`

***

### render()

> **render**(): `void`

Defined in: [src/core/QuadRenderer.ts:260](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L260)

Renders the input texture using the specified material

#### Returns

`void`

***

### toArray()

> **toArray**(): [`TextureDataTypeToBufferType`](../wiki/core.TypeAlias.TextureDataTypeToBufferType)\<`TType`\>

Defined in: [src/core/QuadRenderer.ts:277](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L277)

Obtains a Buffer containing the rendered texture.

#### Returns

[`TextureDataTypeToBufferType`](../wiki/core.TypeAlias.TextureDataTypeToBufferType)\<`TType`\>

a TypedArray containing RGBA values from this renderer

#### Throws

Error if the browser cannot read pixels from this RenderTarget type.

***

### toDataTexture()

> **toDataTexture**(`options?`): `DataTexture`

Defined in: [src/core/QuadRenderer.ts:291](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L291)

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

Defined in: [src/core/QuadRenderer.ts:247](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/core/QuadRenderer.ts#L247)

Instantiates a temporary renderer

#### Returns

`WebGLRenderer`
