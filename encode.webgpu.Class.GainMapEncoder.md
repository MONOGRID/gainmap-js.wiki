[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / GainMapEncoder

# Class: GainMapEncoder

Defined in: [src/encode/webgpu/GainMapEncoder.ts:115](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L115)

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

Defined in: [src/encode/webgpu/GainMapEncoder.ts:131](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L131)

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

Defined in: [src/encode/webgpu/GainMapEncoder.ts:123](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L123)

The gain map node

***

### sdr

> `readonly` **sdr**: [`SDRRenditionNode`](../wiki/encode.webgpu.Class.SDRRenditionNode)

Defined in: [src/encode/webgpu/GainMapEncoder.ts:119](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L119)

The SDR rendition node

## Accessors

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:146](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L146)

Height of the encoded images

##### Returns

`number`

***

### metadata

#### Get Signature

> **get** **metadata**(): [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/encode/webgpu/GainMapEncoder.ts:151](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L151)

The gain map metadata matching the current parameters

##### Returns

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:144](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L144)

Width of the encoded images

##### Returns

`number`

## Methods

### compress()

> **compress**(`renderer`, `options`): `Promise`\<[`GainMapEncoderCompressedResult`](../wiki/encode.webgpu.TypeAlias.GainMapEncoderCompressedResult)\>

Defined in: [src/encode/webgpu/GainMapEncoder.ts:213](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L213)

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

Defined in: [src/encode/webgpu/GainMapEncoder.ts:173](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L173)

Creates a [GainMapNode](../wiki/decode.webgpu.Class.GainMapNode) decoding the encoded result on the fly,
it follows any change to the encoding parameters.
Its `maxDisplayBoost` is initialized to restore the full HDR range, and is not changed afterwards.

#### Returns

[`GainMapNode`](../wiki/decode.webgpu.Class.GainMapNode)

***

### dispose()

> **dispose**(): `void`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:235](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L235)

Disposes the nodes, and the HDR texture if it was created by the encoder from raw data

#### Returns

`void`

***

### fitMaxContentBoost()

> **fitMaxContentBoost**(`renderer`): `Promise`\<`number`\>

Defined in: [src/encode/webgpu/GainMapEncoder.ts:162](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L162)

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

Defined in: [src/encode/webgpu/GainMapEncoder.ts:192](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L192)

Renders (if needed) and reads back the raw SDR rendition and gain map

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`Promise`\<[`GainMapEncoderRawResult`](../wiki/encode.webgpu.TypeAlias.GainMapEncoderRawResult)\>

***

### render()

> **render**(`renderer`): `void`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:182](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/GainMapEncoder.ts#L182)

Renders the SDR rendition and the gain map, only if something changed since the last render

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`void`
