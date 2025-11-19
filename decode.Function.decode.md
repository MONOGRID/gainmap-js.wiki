[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / decode

# Function: decode()

> **decode**(`params`): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`\>

Defined in: [src/decode/webgl/decode.ts:71](https://github.com/MONOGRID/gainmap-js/blob/a0e1c8167e4c1a1c1b4ed4a1519ecf69cd04a916/src/decode/webgl/decode.ts#L71)

Decodes a gain map using a WebGL RenderTarget

## Parameters

### params

[`DecodeParametersWithRenderer`](../wiki/decode.TypeAlias.DecodeParametersWithRenderer)\<`WebGLRenderer`\>

## Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1016`\>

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
