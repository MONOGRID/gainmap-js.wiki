# Module: libultrahdr

## Table of contents

### Interfaces

- [MainModule](../wiki/libultrahdr.MainModule)

### Type Aliases

- [JPEGRInfo](../wiki/libultrahdr#jpegrinfo)
- [UltraHDRMetadata](../wiki/libultrahdr#ultrahdrmetadata)
- [UltraHDRUnpacked](../wiki/libultrahdr#ultrahdrunpacked)

### Decoding

- [decodeJPEGMetadata](../wiki/libultrahdr#decodejpegmetadata)

### Encoding

- [encodeJPEGMetadata](../wiki/libultrahdr#encodejpegmetadata)

### General

- [getLibrary](../wiki/libultrahdr#getlibrary)

## Decoding

### decodeJPEGMetadata

▸ **decodeJPEGMetadata**(`file`): `Promise`<{ `errorMessage`: `any` ; `gainMap`: `any` ; `metadata`: `string` \| `Uint8ClampedArray` \| `ArrayBuffer` \| `Uint8Array` \| `Int8Array` ; `parsedMetadata`: [`GainMapMetadata`](../wiki/index#gainmapmetadata) ; `sdr`: `any` ; `success`: `boolean`  }\>

Decodes a JPEG file with an embedded Gainmap and XMP Metadata (aka JPEG-R)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `file` | `Uint8Array` | A Jpeg file Uint8Array. |

#### Returns

`Promise`<{ `errorMessage`: `any` ; `gainMap`: `any` ; `metadata`: `string` \| `Uint8ClampedArray` \| `ArrayBuffer` \| `Uint8Array` \| `Int8Array` ; `parsedMetadata`: [`GainMapMetadata`](../wiki/index#gainmapmetadata) ; `sdr`: `any` ; `success`: `boolean`  }\>

The decoded data

**`Example`**

```ts
import { decode } from '@monogrid/gainmap-js'
import { decodeJPEGMetadata } from '@monogrid/gainmap-js/libultrahdr'
import { Mesh, MeshBasicMaterial, PlaneGeometry } from 'three'
// fetch a JPEG image containing a gainmap as ArrayBuffer
const gainmap = await (await fetch('gainmap.jpeg')).arrayBuffer()

// extract data from the JPEG
const { sdr, gainMap, parsedMetadata } = await decodeJPEGMetadata(new Uint8Array(gainmap))

// restore the HDR texture
const result = await decode({
  sdr,
  gainMap,
  // this will restore the full HDR range
  maxDisplayBoost: Math.pow(2, parsedMetadata.hdrCapacityMax),
  ...parsedMetadata
})

// result can be used to populate a Texture
const mesh = new Mesh(new PlaneGeometry(), new MeshBasicMaterial({ map: result.renderTarget.texture }))
```

**`Throws`**

if the provided file cannot be parsed or does not contain a valid Gainmap

#### Defined in

[src/libultrahdr.ts:176](https://github.com/MONOGRID/gainmap-js/blob/fc82869/src/libultrahdr.ts#L176)

## Encoding

### encodeJPEGMetadata

▸ **encodeJPEGMetadata**(`encodingResult`): `Promise`<`Uint8Array`\>

Encapsulates a Gainmap into a single JPEG file (aka: JPEG-R) with the base map
as the sdr visualization and the gainMap encoded into a MPF (Multi-Picture Format) tag.

#### Parameters

| Name | Type |
| :------ | :------ |
| `encodingResult` | [`GainMapMetadata`](../wiki/index#gainmapmetadata) & { `gainMap`: [`CompressedImage`](../wiki/index#compressedimage) ; `sdr`: [`CompressedImage`](../wiki/index#compressedimage)  } |

#### Returns

`Promise`<`Uint8Array`\>

an Uint8Array representing a JPEG-R file

**`Example`**

```ts
import { compress, encode, findTextureMinMax } from '@monogrid/gainmap-js'
import { encodeJPEGMetadata } from '@monogrid/gainmap-js/libultrahdr'
import { EXRLoader } from 'three/examples/jsm/loaders/EXRLoader.js'

// load an HDR file
const loader = new EXRLoader()
const image = await loader.loadAsync('image.exr')

// find RAW RGB Max value of a texture
const textureMax = await findTextureMinMax(image)

// Encode the gainmap
const encodingResult = encode({
  image,
  maxContentBoost: Math.max.apply(this, textureMax)
})

// obtain the RAW RGBA SDR buffer and create an ImageData
const sdrImageData = new ImageData(encodingResult.sdr.toArray(), encodingResult.sdr.width, encodingResult.sdr.height)
// obtain the RAW RGBA Gain map buffer and create an ImageData
const gainMapImageData = new ImageData(encodingResult.gainMap.toArray(), encodingResult.gainMap.width, encodingResult.gainMap.height)

// parallel compress the RAW buffers into the specified mimeType
const mimeType = 'image/jpeg'
const quality = 0.9

const [sdr, gainMap] = await Promise.all([
  compress({
    source: sdrImageData,
    mimeType,
    quality,
    flipY: true // output needs to be flipped
  }),
  compress({
    source: gainMapImageData,
    mimeType,
    quality,
    flipY: true // output needs to be flipped
  })
])

// obtain the metadata which will be embedded into
// and XMP tag inside the final JPEG file
const metadata = encodingResult.getMetadata()

// embed the compressed images + metadata into a single
// JPEG file
const jpeg = await encodeJPEGMetadata({
  ...encodingResult,
  ...metadata,
  sdr,
  gainMap
})

// `jpeg` will be an `Uint8Array` which can be saved somewhere
```

**`Throws`**

If `encodingResult.sdr.mimeType !== 'image/jpeg'`

**`Throws`**

If `encodingResult.gainMap.mimeType !== 'image/jpeg'`

#### Defined in

[src/libultrahdr.ts:93](https://github.com/MONOGRID/gainmap-js/blob/fc82869/src/libultrahdr.ts#L93)

## General

### getLibrary

▸ **getLibrary**(): `Promise`<[`MainModule`](../wiki/libultrahdr.MainModule)\>

Instances the WASM module and returns it, only one module will be created upon multiple calls.

#### Returns

`Promise`<[`MainModule`](../wiki/libultrahdr.MainModule)\>

#### Defined in

[src/libultrahdr.ts:16](https://github.com/MONOGRID/gainmap-js/blob/fc82869/src/libultrahdr.ts#L16)

## Other

### JPEGRInfo

Ƭ **JPEGRInfo**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `height` | `number` |
| `width` | `number` |

#### Defined in

libultrahdr-wasm/build/libultrahdr.d.ts:1

___

### UltraHDRMetadata

Ƭ **UltraHDRMetadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `gamma` | `number` |
| `hdrCapacityMax` | `number` |
| `hdrCapacityMin` | `number` |
| `maxContentBoost` | `number` |
| `minContentBoost` | `number` |
| `offsetHdr` | `number` |
| `offsetSdr` | `number` |
| `version` | `ArrayBuffer` \| `Uint8Array` \| `Uint8ClampedArray` \| `Int8Array` \| `string` |

#### Defined in

libultrahdr-wasm/build/libultrahdr.d.ts:6

___

### UltraHDRUnpacked

Ƭ **UltraHDRUnpacked**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `errorMessage` | `any` |
| `gainMap` | `any` |
| `metadata` | `ArrayBuffer` \| `Uint8Array` \| `Uint8ClampedArray` \| `Int8Array` \| `string` |
| `sdr` | `any` |
| `success` | `boolean` |

#### Defined in

libultrahdr-wasm/build/libultrahdr.d.ts:17
