[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / GainMapEncoder

# Class: GainMapEncoder

Defined in: [src/encode/webgpu/GainMapEncoder.ts:121](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L121)

Encodes an HDR image into an SDR rendition + a gain map, on the GPU, with TSL nodes.

[GainMapEncoder.sdr](../wiki/#sdr) and [GainMapEncoder.gainMap](../wiki/#gainmap) are live texture nodes:
every encoding parameter is a uniform, changing one re-renders the affected nodes once, when they're next used.
No renderer is needed until the result is read back with [GainMapEncoder.read](../wiki/#read) or [GainMapEncoder.compress](../wiki/#compress).

Read back images are oriented top to bottom (like `ImageData`), no `flipY` is needed when compressing them.

## Example

```ts
import { GainMapEncoder } from '@monogrid/gainmap-js/encode/webgpu'
import { encodeJPEGMetadata } from '@monogrid/gainmap-js/libultrahdr'
import { EXRLoader } from 'three/examples/jsm/loaders/EXRLoader.js'
import { AgXToneMapping, MeshBasicNodeMaterial, WebGPURenderer } from 'three/webgpu'

const renderer = new WebGPURenderer()
await renderer.init()

const image = await new EXRLoader().loadAsync('image.exr')
const encoder = new GainMapEncoder(image, { toneMapping: AgXToneMapping })
// encode the full HDR range
await encoder.fitMaxContentBoost(renderer)

// live previews, they follow any parameter change
sdrMaterial.colorNode = encoder.sdr
gainMapMaterial.colorNode = encoder.gainMap
hdrMaterial.colorNode = encoder.createPreviewNode() // decodes the encoded result

encoder.sdr.exposure.value = 0.9
encoder.gainMap.gamma.value.setScalar(1.1)

// compress and embed into a single JPEG file
const result = await encoder.compress(renderer, { mimeType: 'image/jpeg', quality: 0.9 })
const jpeg = encodeJPEGMetadata(result)
```

## Constructors

### Constructor

> **new GainMapEncoder**(`image`, `options?`): `GainMapEncoder`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:137](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L137)

#### Parameters

##### image

`DataTextureLoaderTexData` \| [`HDRInput`](../wiki/encode.webgpu.TypeAlias.HDRInput)

the HDR image: a texture, raw texture data (e.g. from a worker) or a TSL node (which requires `width` and `height`)

##### options?

[`GainMapEncoderOptions`](../wiki/encode.webgpu.TypeAlias.GainMapEncoderOptions) = `{}`

encoding parameters, all of them can be changed later through the node uniforms

#### Returns

`GainMapEncoder`

## Properties

### gainMap

> `readonly` **gainMap**: [`GainMapEncoderNode`](../wiki/encode.webgpu.Class.GainMapEncoderNode)

Defined in: [src/encode/webgpu/GainMapEncoder.ts:129](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L129)

The gain map node

***

### sdr

> `readonly` **sdr**: [`SDRRenditionNode`](../wiki/encode.webgpu.Class.SDRRenditionNode)

Defined in: [src/encode/webgpu/GainMapEncoder.ts:125](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L125)

The SDR rendition node

## Accessors

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:152](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L152)

Height of the encoded images

##### Returns

`number`

***

### metadata

#### Get Signature

> **get** **metadata**(): [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/encode/webgpu/GainMapEncoder.ts:157](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L157)

The gain map metadata matching the current parameters

##### Returns

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:150](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L150)

Width of the encoded images

##### Returns

`number`

## Methods

### compress()

> **compress**(`renderer`, `options`): `Promise`\<[`GainMapEncoderCompressedResult`](../wiki/encode.webgpu.TypeAlias.GainMapEncoderCompressedResult)\>

Defined in: [src/encode/webgpu/GainMapEncoder.ts:249](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L249)

Renders (if needed), reads back and compresses the SDR rendition and gain map

#### Parameters

##### renderer

`WebGPURenderer`

##### options

[`CompressOptions`](../wiki/encode.TypeAlias.CompressOptions) & `object`

compression options, `flipY` is not needed

#### Returns

`Promise`\<[`GainMapEncoderCompressedResult`](../wiki/encode.webgpu.TypeAlias.GainMapEncoderCompressedResult)\>

#### Throws

if the browser does not support [createImageBitmap](https://caniuse.com/createimagebitmap)

***

### createPreviewNode()

> **createPreviewNode**(): [`GainMapNode`](../wiki/decode.webgpu.Class.GainMapNode)

Defined in: [src/encode/webgpu/GainMapEncoder.ts:209](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L209)

Creates a [GainMapNode](../wiki/decode.webgpu.Class.GainMapNode) decoding the encoded result on the fly,
it follows any change to the encoding parameters.
Its `maxDisplayBoost` is initialized to restore the full HDR range, and is not changed afterwards.

#### Returns

[`GainMapNode`](../wiki/decode.webgpu.Class.GainMapNode)

***

### dispose()

> **dispose**(): `void`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:271](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L271)

Disposes the nodes, and the HDR texture if it was created by the encoder from raw data

#### Returns

`void`

***

### fitContentBoost()

> **fitContentBoost**(`renderer`): `Promise`\<\{ `max`: `number`; `min`: `number`; \}\>

Defined in: [src/encode/webgpu/GainMapEncoder.ts:189](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L189)

Finds the actual range of the per pixel gain between the HDR image and its current SDR rendition
and uses it as `minContentBoost` / `maxContentBoost`, so that the gain map can restore the HDR image exactly.

Unlike [GainMapEncoder.fitMaxContentBoost](../wiki/#fitmaxcontentboost) this takes the SDR rendition into account:
tone mapping operators like Cineon, AgX or ACES make some pixels of the SDR rendition brighter
(or less saturated) than the HDR image, which requires a `minContentBoost` below 1,
and they compress highlights more than a plain clamp, which may require a `maxContentBoost` above the HDR max.
Exposure, brightness, contrast and saturation have the same effect.

Call it again whenever the SDR rendition or the offsets change.

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`Promise`\<\{ `max`: `number`; `min`: `number`; \}\>

the new `minContentBoost` and `maxContentBoost`

***

### fitMaxContentBoost()

> **fitMaxContentBoost**(`renderer`): `Promise`\<`number`\>

Defined in: [src/encode/webgpu/GainMapEncoder.ts:168](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L168)

Finds the max value of the HDR image and uses it as `maxContentBoost`,
so the full HDR range is encoded.

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`Promise`\<`number`\>

the new `maxContentBoost`

***

### read()

> **read**(`renderer`): `Promise`\<[`GainMapEncoderRawResult`](../wiki/encode.webgpu.TypeAlias.GainMapEncoderRawResult)\>

Defined in: [src/encode/webgpu/GainMapEncoder.ts:228](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L228)

Renders (if needed) and reads back the raw SDR rendition and gain map

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`Promise`\<[`GainMapEncoderRawResult`](../wiki/encode.webgpu.TypeAlias.GainMapEncoderRawResult)\>

***

### render()

> **render**(`renderer`): `void`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:218](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/GainMapEncoder.ts#L218)

Renders the SDR rendition and the gain map, only if something changed since the last render

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`void`
