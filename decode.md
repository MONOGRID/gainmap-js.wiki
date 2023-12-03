# Module: decode

## Table of contents

### References

- [GainMapMetadata](../wiki/decode#gainmapmetadata)
- [HDRJPGLoader](../wiki/decode#hdrjpgloader)
- [QuadRenderer](../wiki/decode#quadrenderer)
- [QuadRendererOptions](../wiki/decode#quadrendereroptions)
- [QuadRendererTextureOptions](../wiki/decode#quadrenderertextureoptions)
- [TextureDataTypeToBufferType](../wiki/decode#texturedatatypetobuffertype)

### Classes

- [MPFExtractor](../wiki/decode.MPFExtractor)

### Type Aliases

- [MPFExtractorOptions](../wiki/decode#mpfextractoroptions)

### Functions

- [extractXMP](../wiki/decode#extractxmp)

### Decoding Functions

- [DecodeParameters](../wiki/decode#decodeparameters)
- [decode](../wiki/decode#decode)
- [extractGainmapFromJPEG](../wiki/decode#extractgainmapfromjpeg)

### Loaders

- [GainMapLoader](../wiki/decode.GainMapLoader)
- [JPEGRLoader](../wiki/decode.JPEGRLoader)

### Materials

- [GainMapDecoderMaterial](../wiki/decode.GainMapDecoderMaterial)

### Specs

- [GainmapDecodingParameters](../wiki/decode#gainmapdecodingparameters)

## Decoding Functions

### DecodeParameters

Ƭ **DecodeParameters**: \{ `gainMap`: `Texture` ; `renderTargetOptions?`: [`QuadRendererTextureOptions`](../wiki/core#quadrenderertextureoptions) ; `renderer?`: `WebGLRenderer` ; `sdr`: `Texture`  } & [`GainmapDecodingParameters`](../wiki/decode#gainmapdecodingparameters) & [`GainMapMetadata`](../wiki/core#gainmapmetadata)

#### Defined in

[src/decode/types.ts:27](https://github.com/MONOGRID/gainmap-js/blob/4ac4157/src/decode/types.ts#L27)

___

### decode

▸ **decode**(`params`): [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

Decodes a gain map using a WebGLRenderTarget

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`DecodeParameters`](../wiki/decode#decodeparameters) |

#### Returns

[`QuadRenderer`](../wiki/core.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

**`Example`**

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

**`Throws`**

if the WebGLRenderer fails to render the gain map

#### Defined in

[src/decode/decode.ts:66](https://github.com/MONOGRID/gainmap-js/blob/4ac4157/src/decode/decode.ts#L66)

___

### extractGainmapFromJPEG

▸ **extractGainmapFromJPEG**(`jpegFile`): `Promise`\<\{ `gainMap`: `Uint8Array` ; `metadata`: [`GainMapMetadata`](../wiki/core#gainmapmetadata) ; `sdr`: `Uint8Array`  }\>

Extracts XMP Metadata and the gain map recovery image
from a single JPEG file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `jpegFile` | `Uint8Array` | an `Uint8Array` containing and encoded JPEG file |

#### Returns

`Promise`\<\{ `gainMap`: `Uint8Array` ; `metadata`: [`GainMapMetadata`](../wiki/core#gainmapmetadata) ; `sdr`: `Uint8Array`  }\>

an sdr `Uint8Array` compressed in JPEG, a gainMap `Uint8Array` compressed in JPEG and the XMP parsed XMP metadata

**`Throws`**

Error if XMP Metadata is not found

**`Throws`**

Error if Gain map image is not found

**`Example`**

```ts
import { FileLoader } from 'three'
import { extractGainmapFromJPEG } from '@monogrid/gainmap-js'

const jpegFile = await new FileLoader()
 .setResponseType('arraybuffer')
 .loadAsync('image.jpg')

const { sdr, gainMap, metadata } = extractGainmapFromJPEG(jpegFile)
```

#### Defined in

[src/decode/extract.ts:25](https://github.com/MONOGRID/gainmap-js/blob/4ac4157/src/decode/extract.ts#L25)

## Other

### GainMapMetadata

Re-exports [GainMapMetadata](../wiki/core#gainmapmetadata)

___

### HDRJPGLoader

Renames and re-exports [JPEGRLoader](../wiki/decode.JPEGRLoader)

___

### QuadRenderer

Re-exports [QuadRenderer](../wiki/core.QuadRenderer)

___

### QuadRendererOptions

Re-exports [QuadRendererOptions](../wiki/core#quadrendereroptions)

___

### QuadRendererTextureOptions

Re-exports [QuadRendererTextureOptions](../wiki/core#quadrenderertextureoptions)

___

### TextureDataTypeToBufferType

Re-exports [TextureDataTypeToBufferType](../wiki/core#texturedatatypetobuffertype)

___

### MPFExtractorOptions

Ƭ **MPFExtractorOptions**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `debug` | `boolean` |
| `extractFII` | `boolean` |
| `extractNonFII` | `boolean` |

#### Defined in

[src/decode/utils/MPFExtractor.ts:1](https://github.com/MONOGRID/gainmap-js/blob/4ac4157/src/decode/utils/MPFExtractor.ts#L1)

___

### extractXMP

▸ **extractXMP**(`input`): `undefined` \| [`GainMapMetadata`](../wiki/core#gainmapmetadata)

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `Uint8Array` |

#### Returns

`undefined` \| [`GainMapMetadata`](../wiki/core#gainmapmetadata)

#### Defined in

[src/decode/utils/extractXMP.ts:31](https://github.com/MONOGRID/gainmap-js/blob/4ac4157/src/decode/utils/extractXMP.ts#L31)

## Specs

### GainmapDecodingParameters

Ƭ **GainmapDecodingParameters**: `Object`

Necessary parameters for decoding a Gainmap

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `maxDisplayBoost` | `number` | The maximum available boost supported by a display, at a given point in time. **`Remarks`** This value can change over time based on device settings and other factors, such as ambient light conditions, or how many bright pixels are on the screen. Non Logarithmic space |

#### Defined in

[src/decode/types.ts:11](https://github.com/MONOGRID/gainmap-js/blob/4ac4157/src/decode/types.ts#L11)
