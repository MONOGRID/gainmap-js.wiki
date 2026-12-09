[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / HDRJPGLoader

# ~~Class: HDRJPGLoader~~

Defined in: [src/decode/webgpu/loaders/HDRJPGLoader.ts:64](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/loaders/HDRJPGLoader.ts#L64)

A Three.js Loader for a JPEG with embedded gainmap metadata (WebGPU version).

## Deprecated

Will be removed in v4.0.0. Use [HDRJPGNodeLoader](../wiki/decode.webgpu.Class.HDRJPGNodeLoader) instead: it is **not a drop-in replacement**, it returns a [GainMapNode](../wiki/decode.webgpu.Class.GainMapNode) instead of a render target, see the [migration guide](https://github.com/MONOGRID/gainmap-js#migrating-to-v400).

## Example

```ts
import { HDRJPGLoader } from '@monogrid/gainmap-js/webgpu'
import {
  EquirectangularReflectionMapping,
  Mesh,
  MeshBasicMaterial,
  PerspectiveCamera,
  PlaneGeometry,
  Scene,
  WebGPURenderer
} from 'three/webgpu'

const renderer = new WebGPURenderer()
await renderer.init()

const loader = new HDRJPGLoader(renderer)
  .setRenderTargetOptions({ mapping: EquirectangularReflectionMapping })

const result = await loader.loadAsync('gainmap.jpeg')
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

- `LoaderBaseWebGPU`\<`string`\>

## Constructors

### Constructor

> **new HDRJPGLoader**(`renderer?`, `manager?`): `HDRJPGLoader`

Defined in: [src/decode/webgpu/loaders/HDRJPGLoader.ts:65](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/loaders/HDRJPGLoader.ts#L65)

#### Parameters

##### renderer?

`WebGPURenderer`

##### manager?

`LoadingManager`

#### Returns

`HDRJPGLoader`

#### Overrides

`LoaderBaseWebGPU<string>.constructor`

## Properties

### ~~\_config~~

> `protected` **\_config**: [`LoaderBaseConfig`](../wiki/decode.Interface.LoaderBaseConfig)\<`WebGPURenderer`, [`QuadRenderer`](../wiki/decode.webgpu.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.webgpu.Class.GainMapDecoderMaterial)\>, [`GainMapDecoderMaterial`](../wiki/decode.webgpu.Class.GainMapDecoderMaterial)\>

Defined in: [src/decode/shared/Loader.ts:38](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L38)

#### Inherited from

`LoaderBaseWebGPU._config`

***

### ~~\_internalLoadingManager~~

> `protected` **\_internalLoadingManager**: `LoadingManager`

Defined in: [src/decode/shared/Loader.ts:37](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L37)

#### Inherited from

`LoaderBaseWebGPU._internalLoadingManager`

## Methods

### ~~createTextures()~~

> `protected` **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/Loader.ts:90](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L90)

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

`LoaderBaseWebGPU.createTextures`

***

### ~~load()~~

> **load**(`url`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/decode.webgpu.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.webgpu.Class.GainMapDecoderMaterial)\>

Defined in: [src/decode/webgpu/loaders/HDRJPGLoader.ts:80](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/loaders/HDRJPGLoader.ts#L80)

Loads a JPEG containing gain map metadata
Renders a normal SDR image if gainmap data is not found

#### Parameters

##### url

`string`

Path to a JPEG file containing embedded gain map metadata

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

[`QuadRenderer`](../wiki/decode.webgpu.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.webgpu.Class.GainMapDecoderMaterial)\>

#### Overrides

`LoaderBaseWebGPU.load`

***

### ~~prepareQuadRenderer()~~

> `protected` **prepareQuadRenderer**(): [`QuadRenderer`](../wiki/decode.webgpu.Class.QuadRenderer)

Defined in: [src/decode/shared/Loader.ts:57](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L57)

#### Returns

[`QuadRenderer`](../wiki/decode.webgpu.Class.QuadRenderer)

#### Inherited from

`LoaderBaseWebGPU.prepareQuadRenderer`

***

### ~~processImages()~~

> `protected` **processImages**(`sdrBuffer`, `gainMapBuffer?`, `imageOrientation?`): `Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

Defined in: [src/decode/shared/Loader.ts:86](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L86)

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

`LoaderBaseWebGPU.processImages`

***

### ~~setRenderer()~~

> **setRenderer**(`renderer`): `HDRJPGLoader`

Defined in: [src/decode/shared/Loader.ts:47](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L47)

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`HDRJPGLoader`

#### Inherited from

`LoaderBaseWebGPU.setRenderer`

***

### ~~setRenderTargetOptions()~~

> **setRenderTargetOptions**(`options`): `HDRJPGLoader`

Defined in: [src/decode/shared/Loader.ts:52](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L52)

#### Parameters

##### options

[`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

#### Returns

`HDRJPGLoader`

#### Inherited from

`LoaderBaseWebGPU.setRenderTargetOptions`

***

### ~~updateQuadRenderer()~~

> `protected` **updateQuadRenderer**(`quadRenderer`, `sdrImage`, `gainMap`, `sdr`, `metadata`): `void`

Defined in: [src/decode/shared/Loader.ts:94](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/Loader.ts#L94)

#### Parameters

##### quadRenderer

[`QuadRenderer`](../wiki/decode.webgpu.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.webgpu.Class.GainMapDecoderMaterial)\> & `object`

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

`LoaderBaseWebGPU.updateQuadRenderer`
