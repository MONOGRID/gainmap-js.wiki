# Class: GainMapLoader

[index](../wiki/index).GainMapLoader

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

- [constructor](../wiki/index.GainMapLoader#constructor)

### Methods

- [load](../wiki/index.GainMapLoader#load)

## Constructors

### constructor

• **new GainMapLoader**(`renderer`, `manager?`): [`GainMapLoader`](../wiki/index.GainMapLoader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderer` | `WebGLRenderer` |
| `manager?` | `LoadingManager` |

#### Returns

[`GainMapLoader`](../wiki/index.GainMapLoader)

#### Inherited from

LoaderBase\<[string, string, string]\>.constructor

#### Defined in

[src/loaders/LoaderBase.ts:28](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/loaders/LoaderBase.ts#L28)

## Methods

### load

▸ **load**(`«destructured»`, `onLoad?`, `onProgress?`, `onError?`): [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)\>

Loads a gainmap using separate data
* sdr image
* gain map image
* metadata json

useful for webp gain maps

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [`string`, `string`, `string`] |
| `onLoad?` | (`data`: [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)\>) => `void` |
| `onProgress?` | (`event`: `ProgressEvent`\<`EventTarget`\>) => `void` |
| `onError?` | (`err`: `unknown`) => `void` |

#### Returns

[`QuadRenderer`](../wiki/index.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)\>

#### Overrides

LoaderBase.load

#### Defined in

[src/loaders/GainMapLoader.ts:72](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/loaders/GainMapLoader.ts#L72)
