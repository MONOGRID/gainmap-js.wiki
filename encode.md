# Module: encode

## Table of contents

### References

- [GainMapMetadata](../wiki/encode#gainmapmetadata)
- [QuadRendererTextureOptions](../wiki/encode#quadrenderertextureoptions)

### Compression

- [CompressOptions](../wiki/encode#compressoptions)
- [CompressParameters](../wiki/encode#compressparameters)
- [CompressedImage](../wiki/encode#compressedimage)
- [CompressionMimeType](../wiki/encode#compressionmimetype)
- [compress](../wiki/encode#compress)

### Encoding Functions

- [encode](../wiki/encode#encode)
- [encodeAndCompress](../wiki/encode#encodeandcompress)
- [getGainMap](../wiki/encode#getgainmap)
- [getSDRRendition](../wiki/encode#getsdrrendition)

### Encoding Parameters

- [EncodingParametersBase](../wiki/encode#encodingparametersbase)
- [EncodingParametersWithCompression](../wiki/encode#encodingparameterswithcompression)

### Materials

- [GainMapEncoderMaterial](../wiki/encode.GainMapEncoderMaterial)
- [SDRMaterial](../wiki/encode.SDRMaterial)

### Specs

- [GainmapEncodingParameters](../wiki/encode#gainmapencodingparameters)

### Utility

- [HDRRawImage](../wiki/encode#hdrrawimage)
- [HDRRawImageBuffer](../wiki/encode#hdrrawimagebuffer)
- [findTextureMinMax](../wiki/encode#findtextureminmax)

## Compression

### CompressOptions

Ƭ **CompressOptions**: `Object`

Options for compressing a RAW RGBA image into the specified mimeType

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `flipY?` | `boolean` | FlipY of the encoding process |
| `mimeType` | [`CompressionMimeType`](../wiki/encode#compressionmimetype) | The mimeType of the output |
| `quality?` | `number` | Encoding quality [0-1] |

#### Defined in

[src/encode/types.ts:129](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L129)

___

### CompressParameters

Ƭ **CompressParameters**: [`CompressOptions`](../wiki/encode#compressoptions) & \{ `source`: `ImageData`  } \| \{ `source`: `Uint8Array` \| `Uint8ClampedArray` ; `sourceMimeType`: `string`  }

#### Defined in

[src/encode/types.ts:161](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L161)

___

### CompressedImage

Ƭ **CompressedImage**: `Object`

Data structure representing a compressed image with a mimeType

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | `Uint8Array` |
| `height` | `number` |
| `mimeType` | [`CompressionMimeType`](../wiki/encode#compressionmimetype) |
| `width` | `number` |

#### Defined in

[src/encode/types.ts:150](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L150)

___

### CompressionMimeType

Ƭ **CompressionMimeType**: ``"image/png"`` \| ``"image/jpeg"`` \| ``"image/webp"``

This library can provide gainmap compressed in these mimeTypes

#### Defined in

[src/encode/types.ts:101](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L101)

___

### compress

▸ **compress**(`params`): `Promise`\<[`CompressedImage`](../wiki/encode#compressedimage)\>

Converts a RAW RGBA image buffer into the provided `mimeType` using the provided `quality`

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`CompressParameters`](../wiki/encode#compressparameters) |

#### Returns

`Promise`\<[`CompressedImage`](../wiki/encode#compressedimage)\>

**`Throws`**

if the browser does not support [createImageBitmap](https://caniuse.com/createimagebitmap)

**`Throws`**

if the provided source image cannot be decoded

**`Throws`**

if the function fails to create a canvas context

#### Defined in

[src/encode/compress.ts:40](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/compress.ts#L40)

## Encoding Functions

### encode

▸ **encode**(`params`): `Object`

Encodes a Gainmap starting from an HDR file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | [`EncodingParametersBase`](../wiki/encode#encodingparametersbase) | Encoding Parameters |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `gainMap` | [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1009``, [`GainMapEncoderMaterial`](../wiki/encode.GainMapEncoderMaterial)\> |
| `getMetadata` | () => [`GainMapMetadata`](../wiki/core#gainmapmetadata) |
| `hdr` | `DataTexture` |
| `sdr` | [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1009``, [`SDRMaterial`](../wiki/encode.SDRMaterial)\> |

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

// do something with encodingResult.gainMap.toArray()
// and encodingResult.sdr.toArray()

// renderers must be manually disposed
encodingResult.sdr.dispose()
encodingResult.gainMap.dispose()
```

#### Defined in

[src/encode/encode.ts:60](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/encode.ts#L60)

___

### encodeAndCompress

▸ **encodeAndCompress**(`params`): `Promise`\<\{ `gainMap`: [`CompressedImage`](../wiki/encode#compressedimage) ; `gainMapMax`: [`number`, `number`, `number`] ; `gainMapMin`: [`number`, `number`, `number`] ; `gamma`: [`number`, `number`, `number`] ; `getMetadata`: () => [`GainMapMetadata`](../wiki/core#gainmapmetadata) ; `hdr`: `DataTexture` = dataTexture; `hdrCapacityMax`: `number` ; `hdrCapacityMin`: `number` ; `offsetHdr`: [`number`, `number`, `number`] ; `offsetSdr`: [`number`, `number`, `number`] ; `rawGainMap`: `Uint8ClampedArray` ; `rawSDR`: `Uint8ClampedArray` ; `sdr`: [`CompressedImage`](../wiki/encode#compressedimage)  }\>

Encodes a Gainmap starting from an HDR file into compressed file formats (`image/jpeg`, `image/webp` or `image/png`).

Uses [encode](../wiki/encode#encode) internally, then pipes the results to [compress](../wiki/encode#compress).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | [`EncodingParametersWithCompression`](../wiki/encode#encodingparameterswithcompression) | Encoding Parameters |

#### Returns

`Promise`\<\{ `gainMap`: [`CompressedImage`](../wiki/encode#compressedimage) ; `gainMapMax`: [`number`, `number`, `number`] ; `gainMapMin`: [`number`, `number`, `number`] ; `gamma`: [`number`, `number`, `number`] ; `getMetadata`: () => [`GainMapMetadata`](../wiki/core#gainmapmetadata) ; `hdr`: `DataTexture` = dataTexture; `hdrCapacityMax`: `number` ; `hdrCapacityMin`: `number` ; `offsetHdr`: [`number`, `number`, `number`] ; `offsetSdr`: [`number`, `number`, `number`] ; `rawGainMap`: `Uint8ClampedArray` ; `rawSDR`: `Uint8ClampedArray` ; `sdr`: [`CompressedImage`](../wiki/encode#compressedimage)  }\>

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

[src/encode/encode-and-compress.ts:50](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/encode-and-compress.ts#L50)

___

### getGainMap

▸ **getGainMap**(`params`): [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1009``, [`GainMapEncoderMaterial`](../wiki/encode.GainMapEncoderMaterial)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | \{ `sdr`: [`QuadRenderer`](../wiki/core.QuadRenderer)\<`TextureDataType`, `Material`\>  } & [`GainmapEncodingParameters`](../wiki/encode#gainmapencodingparameters) & \{ `image`: `DataTexture` \| `EXR` \| `RGBE` \| `LogLuv` ; `renderTargetOptions?`: [`QuadRendererTextureOptions`](../wiki/core#quadrenderertextureoptions) ; `renderer?`: `WebGLRenderer` ; `toneMapping?`: `ToneMapping`  } |

#### Returns

[`QuadRenderer`](../wiki/core.QuadRenderer)\<``1009``, [`GainMapEncoderMaterial`](../wiki/encode.GainMapEncoderMaterial)\>

#### Defined in

[src/encode/get-gainmap.ts:17](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/get-gainmap.ts#L17)

___

### getSDRRendition

▸ **getSDRRendition**(`hdrTexture`, `renderer?`, `toneMapping?`, `renderTargetOptions?`): [`QuadRenderer`](../wiki/core.QuadRenderer)\<``1009``, [`SDRMaterial`](../wiki/encode.SDRMaterial)\>

Renders an SDR Representation of an HDR Image

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hdrTexture` | `DataTexture` | The HDR image to be rendered |
| `renderer?` | `WebGLRenderer` | (optional) WebGLRenderer to use during the rendering, a disposable renderer will be create and destroyed if this is not provided. |
| `toneMapping?` | `ToneMapping` | (optional) Tone mapping to be applied to the SDR Rendition |
| `renderTargetOptions?` | [`QuadRendererTextureOptions`](../wiki/core#quadrenderertextureoptions) | (optional) Options to use when creating the output renderTarget |

#### Returns

[`QuadRenderer`](../wiki/core.QuadRenderer)\<``1009``, [`SDRMaterial`](../wiki/encode.SDRMaterial)\>

**`Throws`**

if the WebGLRenderer fails to render the SDR image

#### Defined in

[src/encode/get-sdr-rendition.ts:25](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/get-sdr-rendition.ts#L25)

## Encoding Parameters

### EncodingParametersBase

Ƭ **EncodingParametersBase**: [`GainmapEncodingParameters`](../wiki/encode#gainmapencodingparameters) & \{ `image`: `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture` ; `renderTargetOptions?`: [`QuadRendererTextureOptions`](../wiki/core#quadrenderertextureoptions) ; `renderer?`: `WebGLRenderer` ; `toneMapping?`: `ToneMapping`  }

Parameters used to Encode a GainMap

#### Defined in

[src/encode/types.ts:73](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L73)

___

### EncodingParametersWithCompression

Ƭ **EncodingParametersWithCompression**: [`EncodingParametersBase`](../wiki/encode#encodingparametersbase) & [`CompressOptions`](../wiki/encode#compressoptions) & \{ `withWorker?`: [`WorkerInterfaceImplementation`](../wiki/worker-interface#workerinterfaceimplementation)  }

Additional parameters to encode a GainMap compressed with a mimeType

#### Defined in

[src/encode/types.ts:182](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L182)

## Other

### GainMapMetadata

Re-exports [GainMapMetadata](../wiki/core#gainmapmetadata)

___

### QuadRendererTextureOptions

Re-exports [QuadRendererTextureOptions](../wiki/core#quadrenderertextureoptions)

## Specs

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

[src/encode/types.ts:14](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L14)

## Utility

### HDRRawImage

Ƭ **HDRRawImage**: `Object`

Raw HDR image data

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | [`HDRRawImageBuffer`](../wiki/encode#hdrrawimagebuffer) |
| `height` | `number` |
| `width` | `number` |

#### Defined in

[src/encode/types.ts:117](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L117)

___

### HDRRawImageBuffer

Ƭ **HDRRawImageBuffer**: `EXR`[``"data"``] \| `RGBE`[``"data"``] \| `LogLuv`[``"data"``]

Accepted HDR image buffers, definitions coming from the THREE.js Library types

#### Defined in

[src/encode/types.ts:109](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/types.ts#L109)

___

### findTextureMinMax

▸ **findTextureMinMax**(`image`, `mode?`, `renderer?`): `number`[]

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `image` | `DataTexture` \| `EXR` \| `RGBE` \| `LogLuv` | `undefined` |
| `mode` | ``"min"`` \| ``"max"`` | `'max'` |
| `renderer?` | `WebGLRenderer` | `undefined` |

#### Returns

`number`[]

#### Defined in

[src/encode/find-texture-min-max.ts:77](https://github.com/MONOGRID/gainmap-js/blob/9376c04/src/encode/find-texture-min-max.ts#L77)
