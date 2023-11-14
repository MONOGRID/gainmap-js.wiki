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

[src/decode/loaders/LoaderBase.ts:28](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/decode/loaders/LoaderBase.ts#L28)

## Methods

### load

▸ **load**(`url`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/decode.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `onLoad?` | (`data`: [`QuadRenderer`](../wiki/decode.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>) => `void` |
| `onProgress?` | (`event`: `ProgressEvent`\<`EventTarget`\>) => `void` |
| `onError?` | (`err`: `unknown`) => `void` |

#### Returns

[`QuadRenderer`](../wiki/decode.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

#### Overrides

LoaderBase.load

#### Defined in

[src/decode/loaders/JPEGRLoader.ts:65](https://github.com/MONOGRID/gainmap-js/blob/eca1d93/src/decode/loaders/JPEGRLoader.ts#L65)
