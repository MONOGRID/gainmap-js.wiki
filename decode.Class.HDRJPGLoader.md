[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / HDRJPGLoader

# Class: HDRJPGLoader

Defined in: [src/decode/webgl/loaders/HDRJPGLoader.ts:59](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgl/loaders/HDRJPGLoader.ts#L59)

A Three.js Loader for a JPEG with embedded gainmap metadata.

## Example

```ts
import { HDRJPGLoader } from '@monogrid/gainmap-js'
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

- `LoaderBaseWebGL`\<`string`\>

## Constructors

### Constructor

> **new HDRJPGLoader**(`renderer?`, `manager?`): `HDRJPGLoader`

Defined in: [src/decode/webgl/loaders/LoaderBaseWebGL.ts:17](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgl/loaders/LoaderBaseWebGL.ts#L17)

#### Parameters

##### renderer?

`WebGLRenderer`

##### manager?

`LoadingManager`

#### Returns

`HDRJPGLoader`

#### Inherited from

`LoaderBaseWebGL<string>.constructor`

## Properties

### \_config

> `protected` **\_config**: [`LoaderBaseConfig`](../wiki/decode.Interface.LoaderBaseConfig)\<`WebGLRenderer`, [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

Defined in: [src/decode/shared/Loader.ts:45](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/shared/Loader.ts#L45)

#### Inherited from

`LoaderBaseWebGL._config`

***

### \_internalLoadingManager

> `protected` **\_internalLoadingManager**: `LoadingManager`

Defined in: [src/decode/shared/Loader.ts:44](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/shared/Loader.ts#L44)

#### Inherited from

`LoaderBaseWebGL._internalLoadingManager`

## Methods

### createTextures()

> `protected` **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/Loader.ts:121](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/shared/Loader.ts#L121)

#### Parameters

##### sdrImage

`HTMLImageElement` \| `ImageBitmap`

##### gainMapImage

`HTMLImageElement` \| `ImageBitmap` \| `undefined`

##### needsFlip

`boolean`

#### Returns

`object`

##### gainMap

> **gainMap**: `Texture`

##### sdr

> **sdr**: `Texture`

#### Inherited from

`LoaderBaseWebGL.createTextures`

***

### load()

> **load**(`url`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

Defined in: [src/decode/webgl/loaders/HDRJPGLoader.ts:70](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgl/loaders/HDRJPGLoader.ts#L70)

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

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

#### Overrides

`LoaderBaseWebGL.load`

***

### prepareQuadRenderer()

> `protected` **prepareQuadRenderer**(): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)

Defined in: [src/decode/shared/Loader.ts:64](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/shared/Loader.ts#L64)

#### Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)

#### Inherited from

`LoaderBaseWebGL.prepareQuadRenderer`

***

### processImages()

> `protected` **processImages**(`sdrBuffer`, `gainMapBuffer?`, `imageOrientation?`): `Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

Defined in: [src/decode/shared/Loader.ts:93](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/shared/Loader.ts#L93)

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

### setRenderer()

> **setRenderer**(`renderer`): `HDRJPGLoader`

Defined in: [src/decode/shared/Loader.ts:54](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/shared/Loader.ts#L54)

#### Parameters

##### renderer

`WebGLRenderer`

#### Returns

`HDRJPGLoader`

#### Inherited from

`LoaderBaseWebGL.setRenderer`

***

### setRenderTargetOptions()

> **setRenderTargetOptions**(`options`): `HDRJPGLoader`

Defined in: [src/decode/shared/Loader.ts:59](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/shared/Loader.ts#L59)

#### Parameters

##### options

[`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

#### Returns

`HDRJPGLoader`

#### Inherited from

`LoaderBaseWebGL.setRenderTargetOptions`

***

### updateQuadRenderer()

> `protected` **updateQuadRenderer**(`quadRenderer`, `sdrImage`, `gainMap`, `sdr`, `metadata`): `void`

Defined in: [src/decode/shared/Loader.ts:155](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/shared/Loader.ts#L155)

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
