[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainMapLoader

# ~~Class: GainMapLoader~~

Defined in: [src/decode/webgl/loaders/GainMapLoader.ts:61](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/webgl/loaders/GainMapLoader.ts#L61)

A Three.js Loader for the gain map format.

## Deprecated

Will be removed in v4.0.0. Use GainMapNodeLoader from `@monogrid/gainmap-js/webgpu` with `WebGPURenderer` (which also has a WebGL2 backend) instead: it is **not a drop-in replacement**, it returns a `GainMapNode` instead of a render target, see the [migration guide](https://github.com/MONOGRID/gainmap-js#migrating-to-v400).

## Example

```ts
import { GainMapLoader } from '@monogrid/gainmap-js'
import {
  EquirectangularReflectionMapping,
  Mesh,
  MeshBasicMaterial,
  PerspectiveCamera,
  PlaneGeometry,
  Scene,
  WebGLRenderer
} from 'three'

const renderer = new WebGLRenderer()

const loader = new GainMapLoader(renderer)
  .setRenderTargetOptions({ mapping: EquirectangularReflectionMapping })

const result = await loader.loadAsync(['sdr.jpeg', 'gainmap.jpeg', 'metadata.json'])
// `result` can be used to populate a Texture

const scene = new Scene()
const mesh = new Mesh(
  new PlaneGeometry(),
  new MeshBasicMaterial({ map: result.renderTarget.texture })
)
scene.add(mesh)
renderer.render(scene, new PerspectiveCamera())

// Starting from three.js r159
// `result.renderTarget.texture` can
// also be used as Equirectangular scene background
//
// it was previously needed to convert it
// to a DataTexture with `result.toDataTexture()`
scene.background = result.renderTarget.texture

// result must be manually disposed
// when you are done using it
result.dispose()
```

## Extends

- `LoaderBaseWebGL`\<\[`string`, `string`, `string`\]\>

## Constructors

### Constructor

> **new GainMapLoader**(`renderer?`, `manager?`): `GainMapLoader`

Defined in: [src/decode/webgl/loaders/GainMapLoader.ts:62](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/webgl/loaders/GainMapLoader.ts#L62)

#### Parameters

##### renderer?

`WebGLRenderer`

##### manager?

`LoadingManager`

#### Returns

`GainMapLoader`

#### Overrides

`LoaderBaseWebGL<[string, string, string]>.constructor`

## Properties

### ~~\_config~~

> `protected` **\_config**: [`LoaderBaseConfig`](../wiki/decode.Interface.LoaderBaseConfig)\<`WebGLRenderer`, [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

Defined in: [src/decode/shared/Loader.ts:38](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/shared/Loader.ts#L38)

#### Inherited from

`LoaderBaseWebGL._config`

***

### ~~\_internalLoadingManager~~

> `protected` **\_internalLoadingManager**: `LoadingManager`

Defined in: [src/decode/shared/Loader.ts:37](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/shared/Loader.ts#L37)

#### Inherited from

`LoaderBaseWebGL._internalLoadingManager`

## Methods

### ~~createTextures()~~

> `protected` **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/Loader.ts:90](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/shared/Loader.ts#L90)

#### Parameters

##### sdrImage

`HTMLImageElement` \| `ImageBitmap`

##### gainMapImage

`HTMLImageElement` \| `ImageBitmap` \| `undefined`

##### needsFlip

`boolean`

#### Returns

`object`

##### ~~gainMap~~

> **gainMap**: `Texture`

##### ~~sdr~~

> **sdr**: `Texture`

#### Inherited from

`LoaderBaseWebGL.createTextures`

***

### ~~load()~~

> **load**(`urls`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

Defined in: [src/decode/webgl/loaders/GainMapLoader.ts:81](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/webgl/loaders/GainMapLoader.ts#L81)

Loads a gainmap using separate data
* sdr image
* gain map image
* metadata json

useful for webp gain maps

#### Parameters

##### urls

\[`string`, `string`, `string`\]

An array in the form of [sdr.jpg, gainmap.jpg, metadata.json]

##### onLoad?

(`data`) => `void`

Load complete callback, will receive the result

##### onProgress?

(`event`) => `void`

Progress callback, will receive a `ProgressEvent`

##### onError?

(`err`) => `void`

Error callback

#### Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

#### Overrides

`LoaderBaseWebGL.load`

***

### ~~prepareQuadRenderer()~~

> `protected` **prepareQuadRenderer**(): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)

Defined in: [src/decode/shared/Loader.ts:57](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/shared/Loader.ts#L57)

#### Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)

#### Inherited from

`LoaderBaseWebGL.prepareQuadRenderer`

***

### ~~processImages()~~

> `protected` **processImages**(`sdrBuffer`, `gainMapBuffer?`, `imageOrientation?`): `Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

Defined in: [src/decode/shared/Loader.ts:86](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/shared/Loader.ts#L86)

#### Parameters

##### sdrBuffer

`ArrayBuffer`

##### gainMapBuffer?

`ArrayBuffer`

##### imageOrientation?

`"flipY"` \| `"from-image"`

#### Returns

`Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

#### Inherited from

`LoaderBaseWebGL.processImages`

***

### ~~setRenderer()~~

> **setRenderer**(`renderer`): `GainMapLoader`

Defined in: [src/decode/shared/Loader.ts:47](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/shared/Loader.ts#L47)

#### Parameters

##### renderer

`WebGLRenderer`

#### Returns

`GainMapLoader`

#### Inherited from

`LoaderBaseWebGL.setRenderer`

***

### ~~setRenderTargetOptions()~~

> **setRenderTargetOptions**(`options`): `GainMapLoader`

Defined in: [src/decode/shared/Loader.ts:52](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/shared/Loader.ts#L52)

#### Parameters

##### options

[`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

#### Returns

`GainMapLoader`

#### Inherited from

`LoaderBaseWebGL.setRenderTargetOptions`

***

### ~~updateQuadRenderer()~~

> `protected` **updateQuadRenderer**(`quadRenderer`, `sdrImage`, `gainMap`, `sdr`, `metadata`): `void`

Defined in: [src/decode/shared/Loader.ts:94](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/shared/Loader.ts#L94)

#### Parameters

##### quadRenderer

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\> & `object`

##### sdrImage

`HTMLImageElement` \| `ImageBitmap`

##### gainMap

`Texture`

##### sdr

`Texture`

##### metadata

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

#### Returns

`void`

#### Inherited from

`LoaderBaseWebGL.updateQuadRenderer`
