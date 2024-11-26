[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainMapLoader

# Class: GainMapLoader

A Three.js Loader for the gain map format.

## Example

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

## Extends

- `LoaderBase`\<[`string`, `string`, `string`]\>

## Constructors

### new GainMapLoader()

> **new GainMapLoader**(`renderer`?, `manager`?): [`GainMapLoader`](../wiki/decode.Class.GainMapLoader)

#### Parameters

• **renderer?**: `WebGLRenderer`

• **manager?**: `LoadingManager`

#### Returns

[`GainMapLoader`](../wiki/decode.Class.GainMapLoader)

#### Inherited from

`LoaderBase<[string, string, string]>.constructor`

#### Defined in

[src/decode/loaders/LoaderBase.ts:34](https://github.com/MONOGRID/gainmap-js/blob/c73fd7a5070af36b0303395c81b8566d620620ee/src/decode/loaders/LoaderBase.ts#L34)

## Methods

### load()

> **load**(`urls`, `onLoad`?, `onProgress`?, `onError`?): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

Loads a gainmap using separate data
* sdr image
* gain map image
* metadata json

useful for webp gain maps

#### Parameters

• **urls**: [`string`, `string`, `string`]

An array in the form of [sdr.jpg, gainmap.jpg, metadata.json]

• **onLoad?**

Load complete callback, will receive the result

• **onProgress?**

Progress callback, will receive a ProgressEvent

• **onError?**

Error callback

#### Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

#### Overrides

`LoaderBase.load`

#### Defined in

[src/decode/loaders/GainMapLoader.ts:73](https://github.com/MONOGRID/gainmap-js/blob/c73fd7a5070af36b0303395c81b8566d620620ee/src/decode/loaders/GainMapLoader.ts#L73)

***

### setRenderTargetOptions()

> **setRenderTargetOptions**(`options`): [`GainMapLoader`](../wiki/decode.Class.GainMapLoader)

Specify the renderTarget options to use when rendering the gain map

#### Parameters

• **options**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

#### Returns

[`GainMapLoader`](../wiki/decode.Class.GainMapLoader)

#### Inherited from

`LoaderBase.setRenderTargetOptions`

#### Defined in

[src/decode/loaders/LoaderBase.ts:57](https://github.com/MONOGRID/gainmap-js/blob/c73fd7a5070af36b0303395c81b8566d620620ee/src/decode/loaders/LoaderBase.ts#L57)

***

### setRenderer()

> **setRenderer**(`renderer`): [`GainMapLoader`](../wiki/decode.Class.GainMapLoader)

Specify the renderer to use when rendering the gain map

#### Parameters

• **renderer**: `WebGLRenderer`

#### Returns

[`GainMapLoader`](../wiki/decode.Class.GainMapLoader)

#### Inherited from

`LoaderBase.setRenderer`

#### Defined in

[src/decode/loaders/LoaderBase.ts:46](https://github.com/MONOGRID/gainmap-js/blob/c73fd7a5070af36b0303395c81b8566d620620ee/src/decode/loaders/LoaderBase.ts#L46)
