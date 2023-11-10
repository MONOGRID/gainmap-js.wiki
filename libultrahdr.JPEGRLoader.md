# Class: JPEGRLoader

[libultrahdr](../wiki/libultrahdr).JPEGRLoader

A Three.js Loader for a JPEG with embedded gainmap metadata.

**`Example`**

```ts
import { JPEGRLoader } from '@monogrid/gainmap-js/libultrahdr'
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

- [constructor](../wiki/libultrahdr.JPEGRLoader#constructor)

### Methods

- [load](../wiki/libultrahdr.JPEGRLoader#load)

## Constructors

### constructor

• **new JPEGRLoader**(`renderer`, `manager?`): [`JPEGRLoader`](../wiki/libultrahdr.JPEGRLoader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderer` | `WebGLRenderer` |
| `manager?` | `LoadingManager` |

#### Returns

[`JPEGRLoader`](../wiki/libultrahdr.JPEGRLoader)

#### Inherited from

LoaderBase\<string\>.constructor

#### Defined in

[src/loaders/LoaderBase.ts:28](https://github.com/MONOGRID/gainmap-js/blob/4b5d3ef/src/loaders/LoaderBase.ts#L28)

## Methods

### load

▸ **load**(`url`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `onLoad?` | (`data`: [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)\>) => `void` |
| `onProgress?` | (`event`: `ProgressEvent`\<`EventTarget`\>) => `void` |
| `onError?` | (`err`: `unknown`) => `void` |

#### Returns

[`QuadRenderer`](../wiki/index.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)\>

#### Overrides

LoaderBase.load

#### Defined in

[src/loaders/JPEGRLoader.ts:64](https://github.com/MONOGRID/gainmap-js/blob/4b5d3ef/src/loaders/JPEGRLoader.ts#L64)
