# Module: index

## Table of contents

### Decoding Functions

- [decode](../wiki/index#decode)
- [decodeToRenderTarget](../wiki/index#decodetorendertarget)

### Decoding Parameters

- [DecodeToDataArrayParameters](../wiki/index#decodetodataarrayparameters)
- [DecodeToRenderTargetParameters](../wiki/index#decodetorendertargetparameters)

### Decoding Results

- [DecodeToRenderTargetResult](../wiki/index#decodetorendertargetresult)

### Encoding Functions

- [convertImageBufferToMimetype](../wiki/index#convertimagebuffertomimetype)
- [encode](../wiki/index#encode)
- [encodeBuffers](../wiki/index#encodebuffers)
- [renderSDR](../wiki/index#rendersdr)

### Encoding Parameters

- [EncodeBuffersParameters](../wiki/index#encodebuffersparameters)
- [EncodeMimetypeParameters](../wiki/index#encodemimetypeparameters)
- [EncodeParameters](../wiki/index#encodeparameters)
- [EncodeParametersBase](../wiki/index#encodeparametersbase)
- [EncodeParametersWithMimetype](../wiki/index#encodeparameterswithmimetype)
- [GainmapEncodingParameters](../wiki/index#gainmapencodingparameters)

### Encoding Results

- [GainmapEncodingResult](../wiki/index#gainmapencodingresult)
- [GainmapRawEncodingResult](../wiki/index#gainmaprawencodingresult)

### Gainmap Specifications

- [GainMapMetadata](../wiki/index#gainmapmetadata)
- [GainmapDecodingParameters](../wiki/index#gainmapdecodingparameters)

### Materials

- [GainMapDecoderMaterial](../wiki/index.GainMapDecoderMaterial)

## Decoding Functions

### decode

▸ **decode**(`params`): `Uint16Array`

Decodes a Gainmap to a raw `Uint16Array` which can be used to popupate a `DataTexture`.

Uses [decodeToRenderTarget](../wiki/index#decodetorendertarget) internally then calls `readRenderTargetPixels` in order to return an `Uint16Array` which can be used to either:
* populate a DataTexture
* store the RAW data somewhere

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`DecodeToDataArrayParameters`](../wiki/index#decodetodataarrayparameters) |

#### Returns

`Uint16Array`

**`See`**

[decodeToRenderTarget](../wiki/index#decodetorendertarget)

#### Defined in

[src/decode.ts:159](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/decode.ts#L159)

___

### decodeToRenderTarget

▸ **decodeToRenderTarget**(`params`): [`DecodeToRenderTargetResult`](../wiki/index#decodetorendertargetresult)

Decodes a gainmap using a WebGLRenderTarget

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`DecodeToRenderTargetParameters`](../wiki/index#decodetorendertargetparameters) |

#### Returns

[`DecodeToRenderTargetResult`](../wiki/index#decodetorendertargetresult)

**`Example`**

```ts
import { decode } from 'gainmap-js'
import { ImageBitmapLoader, Mesh, PlaneGeometry, MeshBasicMaterial } from 'three'

const loader = new ImageBitmapLoader()
loader.setOptions( { imageOrientation: 'flipY' } )

// load SDR Representation
const sdr = await loader.loadAsync('sdr.jpg')
// load Gainmap recovery image
const gainMap = await loader.loadAsync('gainmap.jpg')
// load metadata
const metadata = await (await fetch('metadata.json')).json()

const result = await decodeToRenderTarget({
  sdr,
  gainMap,
  // this will restore the full HDR range
  maxDisplayBoost: Math.pow(2, metadata.hdrCapacityMax)
  ...metadata,
})

// result can be used to populate a Texture
const mesh = new Mesh(new PlaneGeometry(), new MeshBasicMaterial({ map: result.renderTarget.texture }))
```

**`Throws`**

if the WebGLRenderer fails to render the gainmap

#### Defined in

[src/decode.ts:83](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/decode.ts#L83)

## Decoding Parameters

### DecodeToDataArrayParameters

Ƭ **DecodeToDataArrayParameters**: { `gainMap`: `ImageBitmap` ; `renderer?`: `WebGLRenderer` ; `sdr`: `ImageBitmap`  } & [`GainmapDecodingParameters`](../wiki/index#gainmapdecodingparameters) & [`GainMapMetadata`](../wiki/index#gainmapmetadata)

#### Defined in

[src/types.ts:268](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L268)

___

### DecodeToRenderTargetParameters

Ƭ **DecodeToRenderTargetParameters**: `Omit`<[`DecodeToDataArrayParameters`](../wiki/index#decodetodataarrayparameters), ``"renderer"``\> & { `renderer`: `WebGLRenderer`  }

#### Defined in

[src/types.ts:287](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L287)

## Decoding Results

### DecodeToRenderTargetResult

Ƭ **DecodeToRenderTargetResult**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `material` | [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial) | The Material used in the RenderTarget |
| `render` | () => `void` | Render the gainmap after changing its parameters |
| `renderTarget` | `WebGLRenderTarget`<`Texture`\> | The Rendertarget which contains a `texture` which you can use to draw the GainMap |

#### Defined in

[src/types.ts:298](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L298)

## Encoding Functions

### convertImageBufferToMimetype

▸ **convertImageBufferToMimetype**(`params`): `Promise`<{ `data`: `Uint8Array` = arrBuffer; `height`: `number` ; `width`: `number`  }\>

Converts a RAW RGBA image buffer into the provided `mimeType` using the provided `quality`

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`EncodeMimetypeParameters`](../wiki/index#encodemimetypeparameters) |

#### Returns

`Promise`<{ `data`: `Uint8Array` = arrBuffer; `height`: `number` ; `width`: `number`  }\>

**`Throws`**

if the provided source image cannot be decoded

**`Throws`**

if the function fails to create a canvas context

#### Defined in

[src/encode-utils/encode-mimetype.ts:33](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/encode-utils/encode-mimetype.ts#L33)

___

### encode

▸ **encode**<`T`\>(`params`): `Promise`<`T` extends [`EncodeParametersWithMimetype`](../wiki/index#encodeparameterswithmimetype) ? [`GainmapEncodingResult`](../wiki/index#gainmapencodingresult) : [`GainmapRawEncodingResult`](../wiki/index#gainmaprawencodingresult)\>

Encodes a Gainmap starting from an HDR file.

Can optionally use a WebWorker to offload the encoding process to the worker

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`EncodeParameters`](../wiki/index#encodeparameters) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `T` | Encoding Paramaters |

#### Returns

`Promise`<`T` extends [`EncodeParametersWithMimetype`](../wiki/index#encodeparameterswithmimetype) ? [`GainmapEncodingResult`](../wiki/index#gainmapencodingresult) : [`GainmapRawEncodingResult`](../wiki/index#gainmaprawencodingresult)\>

**`Example`**

```ts
import { encode } from 'gainmap-js'
import { EXRLoader } from 'three/examples/jsm/loaders/EXRLoader'

const loader = new EXRLoader()
const image = await loader.loadAsync('image.exr')
// This will:
// * create a WebGLRenderer
// * Render the Gainmap
// * not use a worker
// * dispose the WebGLRenderer
// * return an Uint8Array representing the gainmap data

const gainmap = await encode({image})
```

#### Defined in

[src/encode.ts:41](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/encode.ts#L41)

___

### encodeBuffers

▸ **encodeBuffers**(`params`): `Object`

Calculates a Gainmap stasting from the HDR and the SDR Representation.

This is the core of the encode process and will last many secods depending on the size of your HDR image.

It can be run into a worker in order to avoid blocking the UI.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters) | Encoding Params |

#### Returns

`Object`

| Name | Type | Description |
| :------ | :------ | :------ |
| `gainMap` | `Uint8ClampedArray` | - |
| `gainMapMax` | [`number`, `number`, `number`] | This is log2 of max content boost, which is the maximum allowed ratio of the linear luminance for the Target HDR rendition relative to (divided by) that of the SDR image, at a given pixel. |
| `gainMapMin` | [`number`, `number`, `number`] | This is log2 of min content boost, which is the minimum allowed ratio of the linear luminance for the target HDR rendition relative to (divided by) that of the SDR image, at a given pixel. |
| `gamma` | [`number`, `number`, `number`] | This is the gamma to apply to the stored map values. **`Default Value`** ```ts [1, 1, 1] ``` **`Remarks`** * Typically you can use a gamma of 1.0. * You can use a different value if your gain map has a very uneven distribution of log_recovery(x, y) values. For example, this might apply if a gain map has a lot of detail just above SDR range (represented as small log_recovery(x, y) values), and a very large map_max_log2 for the top end of the HDR rendition's desired brightness (represented by large log_recovery(x, y) values). In this case, you can use a map_gamma higher than 1.0 so that recovery(x, y) can precisely encode the detail in both the low end and high end of log_recovery(x, y). |
| `hdrCapacityMax` | `number` | Stores the value of hdr_capacity_max. This is log2 of the maximum display boost value for which the map is applied completely. **`Remarks`** * This value also affects how much to apply the gain map based on the display boost. * Must be greater than hdrCapacityMin. * Required. |
| `hdrCapacityMin` | `number` | This is log2 of the minimum display boost value for which the map is applied at all. **`Remarks`** * This value also affects how much to apply the gain map based on the display boost. * Must be 0.0 or greater. |
| `offsetHdr` | [`number`, `number`, `number`] | This is the offset to apply to the HDR pixel values during gain map generation and application. **`Default Value`** ```ts [1/64, 1/64, 1/64] ``` |
| `offsetSdr` | [`number`, `number`, `number`] | This is the offset to apply to the SDR pixel values during gain map generation and application **`Default Value`** ```ts [1/64, 1/64, 1/64] ``` |

#### Defined in

[src/encode-utils/encode-buffers.ts:16](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/encode-utils/encode-buffers.ts#L16)

___

### renderSDR

▸ **renderSDR**(`hdrTexture`, `renderer?`): `Uint8ClampedArray`

Renders an SDR Representation of an HDR Image

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hdrTexture` | `DataTexture` | The HDR image to be rendered |
| `renderer?` | `WebGLRenderer` | (optional) WebGLRenderer to use diring the rendering, a disposable renderer will be create and destroyed if this is not provided. |

#### Returns

`Uint8ClampedArray`

**`Throws`**

if the WebGLRenderer fails to render the SDR image

#### Defined in

[src/encode-utils/render-sdr.ts:44](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/encode-utils/render-sdr.ts#L44)

## Encoding Parameters

### EncodeBuffersParameters

Ƭ **EncodeBuffersParameters**: [`GainmapEncodingParameters`](../wiki/index#gainmapencodingparameters) & { `hdr`: `Uint8Array` \| `Uint8ClampedArray` \| `Uint16Array` \| `Float32Array` ; `height`: `number` ; `sdr`: `Uint8ClampedArray` ; `width`: `number`  }

Parameters used to encode a GainMap

#### Defined in

[src/types.ts:227](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L227)

___

### EncodeMimetypeParameters

Ƭ **EncodeMimetypeParameters**: `EncodeMimeTypeOptions` & { `source`: `ImageData`  } \| { `source`: `Uint8Array` \| `Uint8ClampedArray` ; `sourceMimeType`: `string`  }

#### Defined in

[src/types.ts:249](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L249)

___

### EncodeParameters

Ƭ **EncodeParameters**: [`EncodeParametersBase`](../wiki/index#encodeparametersbase) \| [`EncodeParametersWithMimetype`](../wiki/index#encodeparameterswithmimetype)

#### Defined in

[src/types.ts:169](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L169)

___

### EncodeParametersBase

Ƭ **EncodeParametersBase**: [`GainmapEncodingParameters`](../wiki/index#gainmapencodingparameters) & { `image`: `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture` ; `renderer?`: `WebGLRenderer` ; `withWorker?`: `WorkerInterfaceImplementation`  }

Paramaters used to Encode a GainMap

#### Defined in

[src/types.ts:124](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L124)

___

### EncodeParametersWithMimetype

Ƭ **EncodeParametersWithMimetype**: [`EncodeParametersBase`](../wiki/index#encodeparametersbase) & `EncodeMimeTypeOptions`

Additional parameters to encode a GainMap compressed with a mimeType

#### Defined in

[src/types.ts:164](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L164)

___

### GainmapEncodingParameters

Ƭ **GainmapEncodingParameters**: `Object`

Parameters used by content Creators in order to create a GainMap

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `gamma?` | [`number`, `number`, `number`] | This is the gamma to apply to the stored map values. **`Default Value`** ```ts [1, 1, 1] ``` **`Remarks`** * Typically you can use a gamma of 1.0. * You can use a different value if your gain map has a very uneven distribution of log_recovery(x, y) values. For example, this might apply if a gain map has a lot of detail just above SDR range (represented as small log_recovery(x, y) values), and a very large map_max_log2 for the top end of the HDR rendition's desired brightness (represented by large log_recovery(x, y) values). In this case, you can use a map_gamma higher than 1.0 so that recovery(x, y) can precisely encode the detail in both the low end and high end of log_recovery(x, y). |
| `maxContentBoost?` | `number` | This value lets the content creator constrain how much brighter an image can get, when shown on an HDR display, relative to the SDR rendition. **`Remarks`** * This value is a constant for a particular image. For example, if the value is four, then for any given pixel, the linear luminance of the displayed HDR rendition must be, at the most, 4x the linear luminance of the SDR rendition. In practice, this means that the brighter parts of the scene can be shown up to 4x brighter. * In practice, this value is typically greater than 1.0. * Always greater than or equal to Min content boost. |
| `minContentBoost?` | `number` | This value lets the content creator constrain how much darker an image can get, when shown on an HDR display, relative to the SDR rendition. This value is a constant for a particular image. **`Default Value`** ```ts 1 ``` **`Remarks`** * If, for example, the value is 0.5, then for any given pixel, the linear luminance of the displayed HDR rendition must be (at the least) 0.5x the linear luminance of the SDR rendition. * In practice, this value is typically equal to or just less than 1.0. * Always less than or equal to Max content boost. |

#### Defined in

[src/types.ts:72](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L72)

## Encoding Results

### GainmapEncodingResult

Ƭ **GainmapEncodingResult**: { `gainMap`: { `data`: `Uint8Array` ; `height`: `number` ; `width`: `number`  } ; `hdr`: { `data`: `Uint8Array` ; `height`: `number` ; `width`: `number`  } ; `sdr`: { `data`: `Uint8Array` ; `height`: `number` ; `width`: `number`  }  } & [`GainMapMetadata`](../wiki/index#gainmapmetadata)

#### Defined in

[src/types.ts:174](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L174)

___

### GainmapRawEncodingResult

Ƭ **GainmapRawEncodingResult**: { `gainMap`: `Uint8ClampedArray` ; `hdr`: { `data`: `Uint8Array` ; `height`: `number` ; `width`: `number`  } ; `sdr`: `Uint8ClampedArray`  } & [`GainMapMetadata`](../wiki/index#gainmapmetadata)

#### Defined in

[src/types.ts:204](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L204)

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
| `hdrCapacityMax` | `number` | Stores the value of hdr_capacity_max. This is log2 of the maximum display boost value for which the map is applied completely. **`Remarks`** * This value also affects how much to apply the gain map based on the display boost. * Must be greater than hdrCapacityMin. * Required. |
| `hdrCapacityMin` | `number` | This is log2 of the minimum display boost value for which the map is applied at all. **`Remarks`** * This value also affects how much to apply the gain map based on the display boost. * Must be 0.0 or greater. |
| `offsetHdr` | [`number`, `number`, `number`] | This is the offset to apply to the HDR pixel values during gain map generation and application. **`Default Value`** ```ts [1/64, 1/64, 1/64] ``` |
| `offsetSdr` | [`number`, `number`, `number`] | This is the offset to apply to the SDR pixel values during gain map generation and application **`Default Value`** ```ts [1/64, 1/64, 1/64] ``` |

#### Defined in

[src/types.ts:15](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L15)

___

### GainmapDecodingParameters

Ƭ **GainmapDecodingParameters**: `Object`

Parameters for decoding a Gainmap

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `maxDisplayBoost` | `number` | The maximum available boost supported by a display, at a given point in time. **`Remarks`** This value can change over time based on device settings and other factors, such as ambient light conditions, or how many bright pixels are on the screen. |

#### Defined in

[src/types.ts:108](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/types.ts#L108)
