# Module: index

## Table of contents

### Compression

- [CompressOptions](../wiki/index#compressoptions)
- [CompressParameters](../wiki/index#compressparameters)
- [CompressedImage](../wiki/index#compressedimage)
- [CompressionMimeType](../wiki/index#compressionmimetype)
- [compress](../wiki/index#compress)

### Decoding

- [DecodeParameters](../wiki/index#decodeparameters)
- [decode](../wiki/index#decode)

### Encoding Functions

- [encode](../wiki/index#encode)
- [encodeAndCompress](../wiki/index#encodeandcompress)
- [findTextureMinMax](../wiki/index#findtextureminmax)
- [getGainMap](../wiki/index#getgainmap)
- [getSDRRendition](../wiki/index#getsdrrendition)

### Encoding Parameters

- [EncodingParametersBase](../wiki/index#encodingparametersbase)
- [EncodingParametersWithCompression](../wiki/index#encodingparameterswithcompression)

### Gainmap Specifications

- [GainMapMetadata](../wiki/index#gainmapmetadata)
- [GainmapDecodingParameters](../wiki/index#gainmapdecodingparameters)
- [GainmapEncodingParameters](../wiki/index#gainmapencodingparameters)

### General

- [QuadRenderer](../wiki/index.QuadRenderer)
- [HDRRawImage](../wiki/index#hdrrawimage)
- [HDRRawImageBuffer](../wiki/index#hdrrawimagebuffer)
- [TextureDataTypeToBufferType](../wiki/index#texturedatatypetobuffertype)
- [getDataTexture](../wiki/index#getdatatexture)

### Loaders

- [GainMapLoader](../wiki/index.GainMapLoader)

### Materials

- [GainMapDecoderMaterial](../wiki/index.GainMapDecoderMaterial)
- [GainMapEncoderMaterial](../wiki/index.GainMapEncoderMaterial)
- [SDRMaterial](../wiki/index.SDRMaterial)

## Compression

### CompressOptions

Ƭ **CompressOptions**: `Object`

Options for compressing a RAW RGBA image into the specified mimeType

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `flipY?` | `boolean` | FlipY of the encoding process |
| `mimeType` | [`CompressionMimeType`](../wiki/index#compressionmimetype) | The mimeType of the output |
| `quality?` | `number` | Encoding quality [0-1] |

#### Defined in

[src/types.ts:207](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L207)

___

### CompressParameters

Ƭ **CompressParameters**: [`CompressOptions`](../wiki/index#compressoptions) & \{ `source`: `ImageData`  } \| \{ `source`: `Uint8Array` \| `Uint8ClampedArray` ; `sourceMimeType`: `string`  }

#### Defined in

[src/types.ts:239](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L239)

___

### CompressedImage

Ƭ **CompressedImage**: `Object`

Data structure representing a compressed image with a mimeType

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | `Uint8Array` |
| `height` | `number` |
| `mimeType` | [`CompressionMimeType`](../wiki/index#compressionmimetype) |
| `width` | `number` |

#### Defined in

[src/types.ts:228](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L228)

___

### CompressionMimeType

Ƭ **CompressionMimeType**: ``"image/png"`` \| ``"image/jpeg"`` \| ``"image/webp"``

This library can provide gainmap compressed in these mimeTypes

#### Defined in

[src/types.ts:179](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L179)

___

### compress

▸ **compress**(`params`): `Promise`\<[`CompressedImage`](../wiki/index#compressedimage)\>

Converts a RAW RGBA image buffer into the provided `mimeType` using the provided `quality`

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`CompressParameters`](../wiki/index#compressparameters) |

#### Returns

`Promise`\<[`CompressedImage`](../wiki/index#compressedimage)\>

**`Throws`**

if the browser does not support [createImageBitmap](https://caniuse.com/createimagebitmap)

**`Throws`**

if the provided source image cannot be decoded

**`Throws`**

if the function fails to create a canvas context

#### Defined in

[src/encode-utils/compress.ts:34](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/encode-utils/compress.ts#L34)

## Decoding

### DecodeParameters

Ƭ **DecodeParameters**: \{ `gainMap`: `Texture` ; `renderer?`: `WebGLRenderer` ; `sdr`: `Texture`  } & [`GainmapDecodingParameters`](../wiki/index#gainmapdecodingparameters) & [`GainMapMetadata`](../wiki/index#gainmapmetadata)

#### Defined in

[src/types.ts:271](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L271)

___

### decode

▸ **decode**(`params`): [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)\>

Decodes a gain map using a WebGLRenderTarget

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`DecodeParameters`](../wiki/index#decodeparameters) |

#### Returns

[`QuadRenderer`](../wiki/index.QuadRenderer)\<``1016``, [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)\>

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

[src/decode.ts:63](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/decode.ts#L63)

## Encoding Functions

### encode

▸ **encode**(`params`): `Object`

Encodes a Gainmap starting from an HDR file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | [`EncodingParametersBase`](../wiki/index#encodingparametersbase) | Encoding Parameters |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `gainMap` | [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1009``, [`GainMapEncoderMaterial`](../wiki/index.GainMapEncoderMaterial)\> |
| `getMetadata` | () => [`GainMapMetadata`](../wiki/index#gainmapmetadata) |
| `hdr` | `DataTexture` |
| `sdr` | [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1009``, [`SDRMaterial`](../wiki/index.SDRMaterial)\> |

**`Remarks`**

if you do not pass a `renderer` parameter
you must manually dispose the result
```js
const encodingResult = await encode({ ... })
// do something with the buffers
const sdr = encodingResult.sdr.getArray()
const gainMap = encodingResult.gainMap.getArray()
// after that
encodingResult.sdr.dispose()
encodingResult.gainMap.dispose()
```

**`Example`**

```ts
import { encode, findTextureMinMax } from '@monogrid/gainmap-js'
import { EXRLoader } from 'three/examples/jsm/loaders/EXRLoader.js'

// load an HDR file
const loader = new EXRLoader()
const image = await loader.loadAsync('image.exr')

// find RAW RGB Max value of a texture
const textureMax = await findTextureMinMax(image)

// Encode the gainmap
const encodingResult = encode({
  image,
  // this will encode the full HDR range
  maxContentBoost: Math.max.apply(this, textureMax)
})
// can be re-encoded after changing parameters
encodingResult.sdr.material.exposure = 0.9
encodingResult.sdr.render()
// or
encodingResult.gainMap.material.gamma = [1.1, 1.1, 1.1]
encodingResult.gainMap.render()

// must be manually disposed
encodingResult.sdr.dispose()
encodingResult.gainMap.dispose()
```

#### Defined in

[src/encode.ts:57](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/encode.ts#L57)

___

### encodeAndCompress

▸ **encodeAndCompress**(`params`): `Promise`\<\{ `gainMap`: [`CompressedImage`](../wiki/index#compressedimage) ; `gainMapMax`: [`number`, `number`, `number`] ; `gainMapMin`: [`number`, `number`, `number`] ; `gamma`: [`number`, `number`, `number`] ; `getMetadata`: () => [`GainMapMetadata`](../wiki/index#gainmapmetadata) ; `hdr`: `DataTexture` = dataTexture; `hdrCapacityMax`: `number` ; `hdrCapacityMin`: `number` ; `offsetHdr`: [`number`, `number`, `number`] ; `offsetSdr`: [`number`, `number`, `number`] ; `rawGainMap`: `Uint8ClampedArray` ; `rawSDR`: `Uint8ClampedArray` ; `sdr`: [`CompressedImage`](../wiki/index#compressedimage)  }\>

Encodes a Gainmap starting from an HDR file into compressed file formats (`image/jpeg`, `image/webp` or `image/png`).

Uses [encode](../wiki/index#encode) internally, then pipes the results to [compress](../wiki/index#compress).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | [`EncodingParametersWithCompression`](../wiki/index#encodingparameterswithcompression) | Encoding Parameters |

#### Returns

`Promise`\<\{ `gainMap`: [`CompressedImage`](../wiki/index#compressedimage) ; `gainMapMax`: [`number`, `number`, `number`] ; `gainMapMin`: [`number`, `number`, `number`] ; `gamma`: [`number`, `number`, `number`] ; `getMetadata`: () => [`GainMapMetadata`](../wiki/index#gainmapmetadata) ; `hdr`: `DataTexture` = dataTexture; `hdrCapacityMax`: `number` ; `hdrCapacityMin`: `number` ; `offsetHdr`: [`number`, `number`, `number`] ; `offsetSdr`: [`number`, `number`, `number`] ; `rawGainMap`: `Uint8ClampedArray` ; `rawSDR`: `Uint8ClampedArray` ; `sdr`: [`CompressedImage`](../wiki/index#compressedimage)  }\>

**`Remarks`**

if a `renderer` parameter is not provided
This function will automatically dispose its "disposable"
renderer, no need to dispose it manually later

**`Example`**

```ts
import { encodeAndCompress, findTextureMinMax } from '@monogrid/gainmap-js'
import { encodeJPEGMetadata } from '@monogrid/gainmap-js/libultrahdr'
import { EXRLoader } from 'three/examples/jsm/loaders/EXRLoader.js'

// load an HDR file
const loader = new EXRLoader()
const image = await loader.loadAsync('image.exr')

// find RAW RGB Max value of a texture
const textureMax = await findTextureMinMax(image)

// Encode the gainmap
const encodingResult = await encodeAndCompress({
  image,
  maxContentBoost: Math.max.apply(this, textureMax),
  mimeType: 'image/jpeg'
})

// embed the compressed images + metadata into a single
// JPEG file
const jpeg = await encodeJPEGMetadata({
  ...encodingResult,
  sdr: encodingResult.sdr,
  gainMap: encodingResult.gainMap
})

// `jpeg` will be an `Uint8Array` which can be saved somewhere
```

**`Throws`**

if the browser does not support [createImageBitmap](https://caniuse.com/createimagebitmap)

#### Defined in

[src/encode.ts:135](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/encode.ts#L135)

___

### findTextureMinMax

▸ **findTextureMinMax**(`image`, `mode?`, `renderer?`): `number`[]

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `image` | `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture` | `undefined` |
| `mode` | ``"min"`` \| ``"max"`` | `'max'` |
| `renderer?` | `WebGLRenderer` | `undefined` |

#### Returns

`number`[]

#### Defined in

[src/encode-utils/find-texture-min-max.ts:72](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/encode-utils/find-texture-min-max.ts#L72)

___

### getGainMap

▸ **getGainMap**(`params`): [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1009``, [`GainMapEncoderMaterial`](../wiki/index.GainMapEncoderMaterial)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | \{ `sdr`: [`QuadRenderer`](../wiki/index.QuadRenderer)\<`TextureDataType`, `Material`\>  } & [`GainmapEncodingParameters`](../wiki/index#gainmapencodingparameters) & \{ `image`: `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture` ; `renderer?`: `WebGLRenderer` ; `toneMapping?`: `ToneMapping`  } |

#### Returns

[`QuadRenderer`](../wiki/index.QuadRenderer)\<``1009``, [`GainMapEncoderMaterial`](../wiki/index.GainMapEncoderMaterial)\>

#### Defined in

[src/encode-utils/get-gainmap.ts:17](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/encode-utils/get-gainmap.ts#L17)

___

### getSDRRendition

▸ **getSDRRendition**(`hdrTexture`, `renderer?`, `toneMapping?`): [`QuadRenderer`](../wiki/index.QuadRenderer)\<``1009``, [`SDRMaterial`](../wiki/index.SDRMaterial)\>

Renders an SDR Representation of an HDR Image

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hdrTexture` | `DataTexture` | The HDR image to be rendered |
| `renderer?` | `WebGLRenderer` | (optional) WebGLRenderer to use during the rendering, a disposable renderer will be create and destroyed if this is not provided. |
| `toneMapping?` | `ToneMapping` | (optional) Tone mapping to be applied to the SDR Rendition |

#### Returns

[`QuadRenderer`](../wiki/index.QuadRenderer)\<``1009``, [`SDRMaterial`](../wiki/index.SDRMaterial)\>

**`Throws`**

if the WebGLRenderer fails to render the SDR image

#### Defined in

[src/encode-utils/get-sdr-rendition.ts:24](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/encode-utils/get-sdr-rendition.ts#L24)

## Encoding Parameters

### EncodingParametersBase

Ƭ **EncodingParametersBase**: [`GainmapEncodingParameters`](../wiki/index#gainmapencodingparameters) & \{ `image`: `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture` ; `renderer?`: `WebGLRenderer` ; `toneMapping?`: `ToneMapping`  }

Parameters used to Encode a GainMap

#### Defined in

[src/types.ts:155](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L155)

___

### EncodingParametersWithCompression

Ƭ **EncodingParametersWithCompression**: [`EncodingParametersBase`](../wiki/index#encodingparametersbase) & [`CompressOptions`](../wiki/index#compressoptions) & \{ `withWorker?`: [`WorkerInterfaceImplementation`](../wiki/worker-interface#workerinterfaceimplementation)  }

Additional parameters to encode a GainMap compressed with a mimeType

#### Defined in

[src/types.ts:260](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L260)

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

[src/types.ts:14](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L14)

___

### GainmapDecodingParameters

Ƭ **GainmapDecodingParameters**: `Object`

Parameters for decoding a Gainmap

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `maxDisplayBoost` | `number` | The maximum available boost supported by a display, at a given point in time. **`Remarks`** This value can change over time based on device settings and other factors, such as ambient light conditions, or how many bright pixels are on the screen. Non Logarithmic space |

#### Defined in

[src/types.ts:136](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L136)

___

### GainmapEncodingParameters

Ƭ **GainmapEncodingParameters**: `Object`

Parameters used by content Creators in order to create a GainMap

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `gamma?` | [`number`, `number`, `number`] | This is the gamma to apply to the stored map values. **`Default Value`** ```ts [1, 1, 1] ``` **`Remarks`** * Typically you can use a gamma of 1.0. * You can use a different value if your gain map has a very uneven distribution of log_recovery(x, y) values. For example, this might apply if a gain map has a lot of detail just above SDR range (represented as small log_recovery(x, y) values), and a very large map_max_log2 for the top end of the HDR rendition's desired brightness (represented by large log_recovery(x, y) values). In this case, you can use a map_gamma higher than 1.0 so that recovery(x, y) can precisely encode the detail in both the low end and high end of log_recovery(x, y). |
| `maxContentBoost` | `number` | This value lets the content creator constrain how much brighter an image can get, when shown on an HDR display, relative to the SDR rendition. **`Remarks`** * This value is a constant for a particular image. For example, if the value is four, then for any given pixel, the linear luminance of the displayed HDR rendition must be, at the most, 4x the linear luminance of the SDR rendition. In practice, this means that the brighter parts of the scene can be shown up to 4x brighter. * In practice, this value is typically greater than 1.0. * Always greater than or equal to Min content boost. Non Logarithmic space |
| `minContentBoost?` | `number` | This value lets the content creator constrain how much darker an image can get, when shown on an HDR display, relative to the SDR rendition. This value is a constant for a particular image. **`Default Value`** ```ts 1 ``` **`Remarks`** * If, for example, the value is 0.5, then for any given pixel, the linear luminance of the displayed HDR rendition must be (at the least) 0.5x the linear luminance of the SDR rendition. * In practice, this value is typically equal to or just less than 1.0. * Always less than or equal to Max content boost. Non Logarithmic space |
| `offsetHdr?` | [`number`, `number`, `number`] | This is the offset to apply to the HDR pixel values during gain map generation and application. **`Default Value`** ```ts [1/64, 1/64, 1/64] ``` |
| `offsetSdr?` | [`number`, `number`, `number`] | This is the offset to apply to the SDR pixel values during gain map generation and application **`Default Value`** ```ts [1/64, 1/64, 1/64] ``` |

#### Defined in

[src/types.ts:77](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L77)

## General

### HDRRawImage

Ƭ **HDRRawImage**: `Object`

Raw HDR image data

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | [`HDRRawImageBuffer`](../wiki/index#hdrrawimagebuffer) |
| `height` | `number` |
| `width` | `number` |

#### Defined in

[src/types.ts:195](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L195)

___

### HDRRawImageBuffer

Ƭ **HDRRawImageBuffer**: `EXR`[``"data"``] \| `RGBE`[``"data"``] \| `LogLuv`[``"data"``]

Accepted HDR image buffers, definitions coming from the THREE.js Library types

#### Defined in

[src/types.ts:187](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/types.ts#L187)

___

### TextureDataTypeToBufferType

Ƭ **TextureDataTypeToBufferType**\<`TType`\>: `TType` extends typeof `UnsignedByteType` ? `Uint8ClampedArray` : `TType` extends typeof `HalfFloatType` ? `Uint16Array` : `TType` extends typeof `UnsignedIntType` ? `Uint32Array` : `TType` extends typeof `ByteType` ? `Int8Array` : `TType` extends typeof `ShortType` ? `Int16Array` : `TType` extends typeof `IntType` ? `Int32Array` : `TType` extends typeof `FloatType` ? `Float32Array` : `never`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TType` | extends `TextureDataType` |

#### Defined in

[src/utils/QuadRenderer.ts:30](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/utils/QuadRenderer.ts#L30)

___

### getDataTexture

▸ **getDataTexture**(`image`): `DataTexture`

Utility function to obtain a `DataTexture` from various input formats

#### Parameters

| Name | Type |
| :------ | :------ |
| `image` | `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture` |

#### Returns

`DataTexture`

#### Defined in

[src/utils/get-data-texture.ts:14](https://github.com/MONOGRID/gainmap-js/blob/80d6c3d/src/utils/get-data-texture.ts#L14)
