# Module: decode

## Table of contents

### Functions

- [extractGainmapFromJPEG](../wiki/decode#extractgainmapfromjpeg)

### Decoding

- [DecodeParameters](../wiki/decode#decodeparameters)
- [decode](../wiki/decode#decode)

### Gainmap Specifications

- [GainMapMetadata](../wiki/decode#gainmapmetadata)
- [GainmapDecodingParameters](../wiki/decode#gainmapdecodingparameters)

### General

- [QuadRenderer](../wiki/decode.QuadRenderer)
- [TextureDataTypeToBufferType](../wiki/decode#texturedatatypetobuffertype)

### Loaders

- [GainMapLoader](../wiki/decode.GainMapLoader)
- [JPEGRLoader](../wiki/decode.JPEGRLoader)

### Materials

- [GainMapDecoderMaterial](../wiki/decode.GainMapDecoderMaterial)

## Decoding

### DecodeParameters

Ƭ **DecodeParameters**: \{ `gainMap`: `Texture` ; `renderer?`: `WebGLRenderer` ; `sdr`: `Texture`  } & [`GainmapDecodingParameters`](../wiki/decode#gainmapdecodingparameters) & [`GainMapMetadata`](../wiki/decode#gainmapmetadata)

#### Defined in

[src/decode/types.ts:27](https://github.com/MONOGRID/gainmap-js/blob/96986be/src/decode/types.ts#L27)

___

### decode

▸ **decode**(`params`): [`QuadRenderer`](../wiki/decode.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

Decodes a gain map using a WebGLRenderTarget

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`DecodeParameters`](../wiki/decode#decodeparameters) |

#### Returns

[`QuadRenderer`](../wiki/decode.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)\>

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
```

**`Throws`**

if the WebGLRenderer fails to render the gain map

#### Defined in

[src/decode/decode.ts:63](https://github.com/MONOGRID/gainmap-js/blob/96986be/src/decode/decode.ts#L63)

## Gainmap Specifications

### GainMapMetadata

Ƭ **GainMapMetadata**: `Object`

This is the Metadata stored in an encoded Gainmap which is used
to decode it and return an HDR image

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `gainMapMax` | [`number`, `number`, `number`] | This is log2 of max content boost, which is the maximum allowed ratio of the linear luminance for the Target HDR rendition relative to (divided by) that of the SDR image, at a given pixel. |
| `gainMapMin` | [`number`, `number`, `number`] | This is log2 of min content boost, which is the minimum allowed ratio of the linear luminance for the target HDR rendition relative to (divided by) that of the SDR image, at a given pixel. |
| `gamma` | [`number`, `number`, `number`] | This is the gamma to apply to the stored map values. **`Default Value`** ```ts [1, 1, 1] ``` **`Remarks`** * Typically you can use a gamma of 1.0. * You can use a different value if your gain map has a very uneven distribution of log_recovery(x, y) values. For example, this might apply if a gain map has a lot of detail just above SDR range (represented as small log_recovery(x, y) values), and a very large map_max_log2 for the top end of the HDR rendition's desired brightness (represented by large log_recovery(x, y) values). In this case, you can use a map_gamma higher than 1.0 so that recovery(x, y) can precisely encode the detail in both the low end and high end of log_recovery(x, y). |
| `hdrCapacityMax` | `number` | Stores the value of hdr_capacity_max. This is log2 of the maximum display boost value for which the map is applied completely. **`Remarks`** * This value also affects how much to apply the gain map based on the display boost. * Must be greater than hdrCapacityMin. * Required. Logarithmic space |
| `hdrCapacityMin` | `number` | This is log2 of the minimum display boost value for which the map is applied at all. **`Remarks`** * This value also affects how much to apply the gain map based on the display boost. * Must be 0.0 or greater. Logarithmic space |
| `offsetHdr` | [`number`, `number`, `number`] | This is the offset to apply to the HDR pixel values during gain map generation and application. **`Default Value`** ```ts [1/64, 1/64, 1/64] ``` |
| `offsetSdr` | [`number`, `number`, `number`] | This is the offset to apply to the SDR pixel values during gain map generation and application **`Default Value`** ```ts [1/64, 1/64, 1/64] ``` |

#### Defined in

[src/core/types.ts:8](https://github.com/MONOGRID/gainmap-js/blob/96986be/src/core/types.ts#L8)

___

### GainmapDecodingParameters

Ƭ **GainmapDecodingParameters**: `Object`

Parameters for decoding a Gainmap

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `maxDisplayBoost` | `number` | The maximum available boost supported by a display, at a given point in time. **`Remarks`** This value can change over time based on device settings and other factors, such as ambient light conditions, or how many bright pixels are on the screen. Non Logarithmic space |

#### Defined in

[src/decode/types.ts:11](https://github.com/MONOGRID/gainmap-js/blob/96986be/src/decode/types.ts#L11)

## General

### TextureDataTypeToBufferType

Ƭ **TextureDataTypeToBufferType**\<`TType`\>: `TType` extends typeof `UnsignedByteType` ? `Uint8ClampedArray` : `TType` extends typeof `HalfFloatType` ? `Uint16Array` : `TType` extends typeof `UnsignedIntType` ? `Uint32Array` : `TType` extends typeof `ByteType` ? `Int8Array` : `TType` extends typeof `ShortType` ? `Int16Array` : `TType` extends typeof `IntType` ? `Int32Array` : `TType` extends typeof `FloatType` ? `Float32Array` : `never`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TType` | extends `TextureDataType` |

#### Defined in

[src/core/QuadRenderer.ts:31](https://github.com/MONOGRID/gainmap-js/blob/96986be/src/core/QuadRenderer.ts#L31)

## Other

### extractGainmapFromJPEG

▸ **extractGainmapFromJPEG**(`jpegFile`): `Promise`\<\{ `gainMap`: `Uint8Array` ; `metadata`: [`GainMapMetadata`](../wiki/decode#gainmapmetadata) ; `sdr`: `Uint8Array`  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `jpegFile` | `Uint8Array` |

#### Returns

`Promise`\<\{ `gainMap`: `Uint8Array` ; `metadata`: [`GainMapMetadata`](../wiki/decode#gainmapmetadata) ; `sdr`: `Uint8Array`  }\>

#### Defined in

[src/decode/extract.ts:8](https://github.com/MONOGRID/gainmap-js/blob/96986be/src/decode/extract.ts#L8)
