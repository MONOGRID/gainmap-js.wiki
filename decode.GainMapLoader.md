# Class: GainMapLoader

[decode](../wiki/decode).GainMapLoader

A Three.js Loader for the gain map format.

**`Example`**

```ts
import { GainMapLoader } from '@monogrid/gainmap-js'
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

const loader = new GainMapLoader(renderer)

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
scene.background.mapping = EquirectangularReflectionMapping

// result must be manually disposed
// when you are done using it
result.dispose()
```

## Hierarchy

- `LoaderBase`\<[`string`, `string`, `string`]\>

  ↳ **`GainMapLoader`**

## Table of contents

### Constructors

- [constructor](../wiki/decode.GainMapLoader#constructor)

### Methods

- [load](../wiki/decode.GainMapLoader#load)
- [setRenderTargetOptions](../wiki/decode.GainMapLoader#setrendertargetoptions)
- [setRenderer](../wiki/decode.GainMapLoader#setrenderer)

## Constructors

### constructor

• **new GainMapLoader**(`renderer?`, `manager?`): [`GainMapLoader`](../wiki/decode.GainMapLoader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderer?` | `WebGLRenderer` |
| `manager?` | `LoadingManager` |

#### Returns

[`GainMapLoader`](../wiki/decode.GainMapLoader)

#### Inherited from

LoaderBase\<[string, string, string]\>.constructor

#### Defined in

[src/decode/loaders/LoaderBase.ts:34](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/decode/loaders/LoaderBase.ts#L34)

## Methods

### load

▸ **load**(`urls`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

Loads a gainmap using separate data
* sdr image
* gain map image
* metadata json

useful for webp gain maps

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `urls` | [`string`, `string`, `string`] | An array in the form of [sdr.jpg, gainmap.jpg, metadata.json] |
| `onLoad?` | (`data`: [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>) => `void` | Load complete callback, will receive the result |
| `onProgress?` | (`event`: `ProgressEvent`\<`EventTarget`\>) => `void` | Progress callback, will receive a ProgressEvent |
| `onError?` | (`err`: `unknown`) => `void` | Error callback |

#### Returns

[`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

#### Overrides

LoaderBase.load

#### Defined in

[src/decode/loaders/GainMapLoader.ts:73](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/decode/loaders/GainMapLoader.ts#L73)

___

### setRenderTargetOptions

▸ **setRenderTargetOptions**(`options`): [`GainMapLoader`](../wiki/decode.GainMapLoader)

Specify the renderTarget options to use when rendering the gain map

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`QuadRendererTextureOptions`](../wiki/core#quadrenderertextureoptions) |

#### Returns

[`GainMapLoader`](../wiki/decode.GainMapLoader)

#### Inherited from

LoaderBase.setRenderTargetOptions

#### Defined in

[src/decode/loaders/LoaderBase.ts:57](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/decode/loaders/LoaderBase.ts#L57)

___

### setRenderer

▸ **setRenderer**(`renderer`): [`GainMapLoader`](../wiki/decode.GainMapLoader)

Specify the renderer to use when rendering the gain map

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderer` | `WebGLRenderer` |

#### Returns

[`GainMapLoader`](../wiki/decode.GainMapLoader)

#### Inherited from

LoaderBase.setRenderer

#### Defined in

[src/decode/loaders/LoaderBase.ts:46](https://github.com/MONOGRID/gainmap-js/blob/490df10/src/decode/loaders/LoaderBase.ts#L46)
