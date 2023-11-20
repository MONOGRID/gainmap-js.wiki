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

const result = loader.load(['sdr.jpeg', 'gainmap.jpeg', 'metadata.json'])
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

- `LoaderBase`\<[`string`, `string`, `string`]\>

  ↳ **`GainMapLoader`**

## Table of contents

### Constructors

- [constructor](../wiki/decode.GainMapLoader#constructor)

### Properties

- [\_internalLoadingManager](../wiki/decode.GainMapLoader#_internalloadingmanager)

### Methods

- [load](../wiki/decode.GainMapLoader#load)

## Constructors

### constructor

• **new GainMapLoader**(`renderer`, `manager?`): [`GainMapLoader`](../wiki/decode.GainMapLoader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderer` | `WebGLRenderer` |
| `manager?` | `LoadingManager` |

#### Returns

[`GainMapLoader`](../wiki/decode.GainMapLoader)

#### Inherited from

LoaderBase\<[string, string, string]\>.constructor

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

[src/decode/loaders/GainMapLoader.ts:69](https://github.com/MONOGRID/gainmap-js/blob/cbb07ba/src/decode/loaders/GainMapLoader.ts#L69)
