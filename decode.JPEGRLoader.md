# Class: JPEGRLoader

[decode](../wiki/decode).JPEGRLoader

A Three.js Loader for a JPEG with embedded gainmap metadata.

**`Example`**

```ts
import { HDRJPGLoader } from '@monogrid/gainmap-js'
import {
  EquirectangularReflectionMapping,
  LinearFilter,
  Mesh,
  MeshBasicMaterial,
  PerspectiveCamera,
  PlaneGeometry,
  Scene,
  WebGLRenderer
} from 'three'

const renderer = new WebGLRenderer()

const loader = new HDRJPGLoader(renderer)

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
scene.background.mapping = EquirectangularReflectionMapping

// result must be manually disposed
// when you are done using it
result.dispose()
```

## Hierarchy

- `LoaderBase`\<`string`\>

  ↳ **`JPEGRLoader`**

## Table of contents

### Constructors

- [constructor](../wiki/decode.JPEGRLoader#constructor)

### Methods

- [load](../wiki/decode.JPEGRLoader#load)
- [setRenderTargetOptions](../wiki/decode.JPEGRLoader#setrendertargetoptions)
- [setRenderer](../wiki/decode.JPEGRLoader#setrenderer)

## Constructors

### constructor

• **new JPEGRLoader**(`renderer?`, `manager?`): [`JPEGRLoader`](../wiki/decode.JPEGRLoader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderer?` | `WebGLRenderer` |
| `manager?` | `LoadingManager` |

#### Returns

[`JPEGRLoader`](../wiki/decode.JPEGRLoader)

#### Inherited from

LoaderBase\<string\>.constructor

#### Defined in

[src/decode/loaders/LoaderBase.ts:34](https://github.com/MONOGRID/gainmap-js/blob/c854165/src/decode/loaders/LoaderBase.ts#L34)

## Methods

### load

▸ **load**(`url`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

Loads a JPEG containing gain map metadata
Renders a normal SDR image if gainmap data is not found

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | An array in the form of [sdr.jpg, gainmap.jpg, metadata.json] |
| `onLoad?` | (`data`: [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>) => `void` | Load complete callback, will receive the result |
| `onProgress?` | (`event`: `ProgressEvent`\<`EventTarget`\>) => `void` | Progress callback, will receive a ProgressEvent |
| `onError?` | (`err`: `unknown`) => `void` | Error callback |

#### Returns

[`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

#### Overrides

LoaderBase.load

#### Defined in

[src/decode/loaders/HDRJPGLoader.ts:73](https://github.com/MONOGRID/gainmap-js/blob/c854165/src/decode/loaders/HDRJPGLoader.ts#L73)

___

### setRenderTargetOptions

▸ **setRenderTargetOptions**(`options`): [`JPEGRLoader`](../wiki/decode.JPEGRLoader)

Specify the renderTarget options to use when rendering the gain map

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`QuadRendererTextureOptions`](../wiki/core#quadrenderertextureoptions) |

#### Returns

[`JPEGRLoader`](../wiki/decode.JPEGRLoader)

#### Inherited from

LoaderBase.setRenderTargetOptions

#### Defined in

[src/decode/loaders/LoaderBase.ts:57](https://github.com/MONOGRID/gainmap-js/blob/c854165/src/decode/loaders/LoaderBase.ts#L57)

___

### setRenderer

▸ **setRenderer**(`renderer`): [`JPEGRLoader`](../wiki/decode.JPEGRLoader)

Specify the renderer to use when rendering the gain map

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderer` | `WebGLRenderer` |

#### Returns

[`JPEGRLoader`](../wiki/decode.JPEGRLoader)

#### Inherited from

LoaderBase.setRenderer

#### Defined in

[src/decode/loaders/LoaderBase.ts:46](https://github.com/MONOGRID/gainmap-js/blob/c854165/src/decode/loaders/LoaderBase.ts#L46)
