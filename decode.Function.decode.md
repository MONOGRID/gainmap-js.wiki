[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / decode

# ~~Function: decode()~~

> **decode**(`params`): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`\>

Defined in: [src/decode/webgl/decode.ts:73](https://github.com/MONOGRID/gainmap-js/blob/4bb8f6c9f1070cab7e040f9f94c41d5c41770b20/src/decode/webgl/decode.ts#L73)

Decodes a gain map using a WebGL RenderTarget

## Parameters

### params

[`DecodeParametersWithRenderer`](../wiki/decode.TypeAlias.DecodeParametersWithRenderer)\<`WebGLRenderer`\>

## Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`\>

## Deprecated

Will be removed in v4.0.0. Use `gainMapNode()` from `@monogrid/gainmap-js/webgpu` with `WebGPURenderer` (which also has a WebGL2 backend) instead: it is **not a drop-in replacement**, it returns a `GainMapNode` instead of a render target, see the [migration guide](https://github.com/MONOGRID/gainmap-js#migrating-to-v400).

## Example

```ts
import { decode } from '@monogrid/gainmap-js'
import {
  Mesh,
  MeshBasicMaterial,
  PerspectiveCamera,
  PlaneGeometry,
  Scene,
  TextureLoader,
  WebGLRenderer
} from 'three'

const renderer = new WebGLRenderer()

const textureLoader = new TextureLoader()

// load SDR Representation
const sdr = await textureLoader.loadAsync('sdr.jpg')
// load Gain map recovery image
const gainMap = await textureLoader.loadAsync('gainmap.jpg')
// load metadata
const metadata = await (await fetch('metadata.json')).json()

const result = decode({
  sdr,
  gainMap,
  // this allows to use `result.renderTarget.texture` directly
  renderer,
  // this will restore the full HDR range
  maxDisplayBoost: Math.pow(2, metadata.hdrCapacityMax),
  ...metadata
})

const scene = new Scene()
// `result` can be used to populate a Texture
const mesh = new Mesh(
  new PlaneGeometry(),
  new MeshBasicMaterial({ map: result.renderTarget.texture })
)
scene.add(mesh)
renderer.render(scene, new PerspectiveCamera())

// result must be manually disposed
// when you are done using it
result.dispose()
```

## Throws

if the WebGLRenderer fails to render the gain map
