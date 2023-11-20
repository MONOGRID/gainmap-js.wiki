# Class: JPEGRLoader

[decode](../wiki/decode).JPEGRLoader

A Three.js Loader for a JPEG with embedded gainmap metadata.

**`Example`**

```ts
import { JPEGRLoader } from '@monogrid/gainmap-js'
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

const loader = new JPEGRLoader(renderer)

const result = loader.load('gainmap.jpeg')
// `result` can be used to populate a Texture

const scene = new Scene()
const mesh = new Mesh(
  new PlaneGeometry(),
  new MeshBasicMaterial({ map: result.renderTarget.texture })
)
scene.add(mesh)
renderer.render(scene, new PerspectiveCamera())

// `result.renderTarget.texture` must be
// converted to `DataTexture` in order
// to use it as Equirectangular scene background
// if needed

scene.background = result.toDataTexture()
scene.background.mapping = EquirectangularReflectionMapping
scene.background.minFilter = LinearFilter
```

## Hierarchy

- `LoaderBase`\<`string`\>

  ↳ **`JPEGRLoader`**

## Table of contents

### Constructors

- [constructor](../wiki/decode.JPEGRLoader#constructor)

### Properties

- [\_internalLoadingManager](../wiki/decode.JPEGRLoader#_internalloadingmanager)

### Methods

- [load](../wiki/decode.JPEGRLoader#load)

## Constructors

### constructor

• **new JPEGRLoader**(`renderer`, `manager?`): [`JPEGRLoader`](../wiki/decode.JPEGRLoader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderer` | `WebGLRenderer` |
| `manager?` | `LoadingManager` |

#### Returns

[`JPEGRLoader`](../wiki/decode.JPEGRLoader)

#### Inherited from

LoaderBase\<string\>.constructor

#### Defined in

[src/decode/loaders/LoaderBase.ts:44](https://github.com/MONOGRID/gainmap-js/blob/cbb07ba/src/decode/loaders/LoaderBase.ts#L44)

## Properties

### \_internalLoadingManager

• `Protected` **\_internalLoadingManager**: `LoadingManager`

#### Inherited from

LoaderBase.\_internalLoadingManager

#### Defined in

[src/decode/loaders/LoaderBase.ts:38](https://github.com/MONOGRID/gainmap-js/blob/cbb07ba/src/decode/loaders/LoaderBase.ts#L38)

## Methods

### load

▸ **load**(`url`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

Loads a JPEGR Image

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

[src/decode/loaders/HDRJPGLoader.ts:66](https://github.com/MONOGRID/gainmap-js/blob/cbb07ba/src/decode/loaders/HDRJPGLoader.ts#L66)
