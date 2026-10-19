[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / decode

# ~~Function: decode()~~

> **decode**(`params`): `Promise`\<[`QuadRenderer`](../wiki/decode.webgpu.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.webgpu.Class.GainMapDecoderMaterial)\>\>

Defined in: [src/decode/webgpu/decode.ts:73](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/decode/webgpu/decode.ts#L73)

Decodes a gain map using WebGPU RenderTarget

## Parameters

### params

[`DecodeParametersWithRenderer`](../wiki/decode.TypeAlias.DecodeParametersWithRenderer)\<`WebGPURenderer`\>

## Returns

`Promise`\<[`QuadRenderer`](../wiki/decode.webgpu.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.webgpu.Class.GainMapDecoderMaterial)\>\>

## Deprecated

Will be removed in v4.0.0. Use [gainMapNode](../wiki/decode.webgpu.Function.gainMapNode) instead: it is **not a drop-in replacement**, it returns a [GainMapNode](../wiki/decode.webgpu.Class.GainMapNode) instead of a render target, see the [migration guide](https://github.com/MONOGRID/gainmap-js#migrating-to-v400).

## Example

```ts
import { decode } from '@monogrid/gainmap-js/webgpu'
import {
  Mesh,
  MeshBasicMaterial,
  PerspectiveCamera,
  PlaneGeometry,
  Scene,
  TextureLoader,
  WebGPURenderer
} from 'three/webgpu'

const renderer = new WebGPURenderer()

const textureLoader = new TextureLoader()

// load SDR Representation
const sdr = await textureLoader.loadAsync('sdr.jpg')
// load Gain map recovery image
const gainMap = await textureLoader.loadAsync('gainmap.jpg')
// load metadata
const metadata = await (await fetch('metadata.json')).json()

const result = await decode({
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

if the WebGPURenderer fails to render the gain map
