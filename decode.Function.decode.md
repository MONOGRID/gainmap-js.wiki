[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / decode

# Function: decode()

> **decode**(`params`): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

Decodes a gain map using a WebGLRenderTarget

## Parameters

• **params**: [`DecodeParameters`](../wiki/decode.TypeAlias.DecodeParameters)

## Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`, [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)\>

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

if the WebGLRenderer fails to render the gain map

## Defined in

[src/decode/decode.ts:66](https://github.com/MONOGRID/gainmap-js/blob/b81d71a8fd48726885d12887debb6f45e530414e/src/decode/decode.ts#L66)
