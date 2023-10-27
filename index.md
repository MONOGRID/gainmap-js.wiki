# Module: index

## Table of contents

### Classes

- [GainMapDecoderMaterial](../wiki/index.GainMapDecoderMaterial)

### Type Aliases

- [DecodeToDataArrayParameters](../wiki/index#decodetodataarrayparameters)
- [DecodeToRenderTargetParameters](../wiki/index#decodetorendertargetparameters)
- [EncodeBuffersParameters](../wiki/index#encodebuffersparameters)
- [EncodeMimetypeParameters](../wiki/index#encodemimetypeparameters)
- [EncodeParameters](../wiki/index#encodeparameters)
- [EncodeParametersBase](../wiki/index#encodeparametersbase)
- [EncodeParametersWithMimetype](../wiki/index#encodeparameterswithmimetype)
- [GainMapMetadata](../wiki/index#gainmapmetadata)
- [GainmapDecodingParameters](../wiki/index#gainmapdecodingparameters)
- [GainmapEncodingParameters](../wiki/index#gainmapencodingparameters)
- [GainmapEncodingResult](../wiki/index#gainmapencodingresult)
- [GainmapRawEncodingResult](../wiki/index#gainmaprawencodingresult)

### Functions

- [convertImageBufferToMimetype](../wiki/index#convertimagebuffertomimetype)
- [decode](../wiki/index#decode)
- [decodeToRenderTarget](../wiki/index#decodetorendertarget)
- [encode](../wiki/index#encode)
- [encodeBuffers](../wiki/index#encodebuffers)
- [renderSDR](../wiki/index#rendersdr)

## Type Aliases

### DecodeToDataArrayParameters

Ƭ **DecodeToDataArrayParameters**: { `gainMap`: `ImageBitmap` ; `renderer?`: `WebGLRenderer` ; `sdr`: `ImageBitmap`  } & [`GainmapDecodingParameters`](../wiki/index#gainmapdecodingparameters) & [`GainMapMetadata`](../wiki/index#gainmapmetadata)

#### Defined in

[src/types.ts:240](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L240)

___

### DecodeToRenderTargetParameters

Ƭ **DecodeToRenderTargetParameters**: `Omit`<[`DecodeToDataArrayParameters`](../wiki/index#decodetodataarrayparameters), ``"renderer"``\> & { `renderer`: `WebGLRenderer`  }

#### Defined in

[src/types.ts:256](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L256)

___

### EncodeBuffersParameters

Ƭ **EncodeBuffersParameters**: [`GainmapEncodingParameters`](../wiki/index#gainmapencodingparameters) & { `hdr`: `Uint8Array` \| `Uint8ClampedArray` \| `Uint16Array` \| `Float32Array` ; `height`: `number` ; `sdr`: `Uint8ClampedArray` ; `width`: `number`  }

Parameters used to encode a GainMap

#### Defined in

[src/types.ts:205](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L205)

___

### EncodeMimetypeParameters

Ƭ **EncodeMimetypeParameters**: `EncodeMimeTypeOptions` & { `source`: `ImageData`  } \| { `source`: `Uint8Array` \| `Uint8ClampedArray` ; `sourceMimeType`: `string`  }

#### Defined in

[src/types.ts:224](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L224)

___

### EncodeParameters

Ƭ **EncodeParameters**: [`EncodeParametersBase`](../wiki/index#encodeparametersbase) \| [`EncodeParametersWithMimetype`](../wiki/index#encodeparameterswithmimetype)

#### Defined in

[src/types.ts:151](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L151)

___

### EncodeParametersBase

Ƭ **EncodeParametersBase**: [`GainmapEncodingParameters`](../wiki/index#gainmapencodingparameters) & { `image`: `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture` ; `renderer?`: `WebGLRenderer` ; `withWorker?`: `WorkerInterfaceImplementation`  }

Paramaters used to Encode a GainMap

#### Defined in

[src/types.ts:113](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L113)

___

### EncodeParametersWithMimetype

Ƭ **EncodeParametersWithMimetype**: [`EncodeParametersBase`](../wiki/index#encodeparametersbase) & `EncodeMimeTypeOptions`

Additional parameters to encode a GainMap compressed with a mimeType

#### Defined in

[src/types.ts:147](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L147)

___

### GainMapMetadata

Ƭ **GainMapMetadata**: `Object`

This is the Metadata stored in an encoded Gainmap which is used
to decode it and return an HDR image

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `gainMapMax` | [`number`, `number`, `number`] | This is log2 of max content boost, which is the maximum allowed ratio of the linear luminance for the Target HDR rendition relative to (divided by) that of the SDR image, at a given pixel. |
| `gainMapMin` | [`number`, `number`, `number`] | This is log2 of min content boost, which is the minimum allowed ratio of the linear luminance for the target HDR rendition relative to (divided by) that of the SDR image, at a given pixel. |
| `gamma` | [`number`, `number`, `number`] | This is the gamma to apply to the stored map values. Typically you can use a gamma of 1.0. You can use a different value if your gain map has a very uneven distribution of log_recovery(x, y) values. For example, this might apply if a gain map has a lot of detail just above SDR range (represented as small log_recovery(x, y) values), and a very large map_max_log2 for the top end of the HDR rendition's desired brightness (represented by large log_recovery(x, y) values). In this case, you can use a map_gamma higher than 1.0 so that recovery(x, y) can precisely encode the detail in both the low end and high end of log_recovery(x, y). |
| `hdrCapacityMax` | `number` | Stores the value of hdr_capacity_max. This is log2 of the maximum display boost value for which the map is applied completely. This value also affects how much to apply the gain map based on the display boost. Must be greater than hdrCapacityMin. Required. |
| `hdrCapacityMin` | `number` | This is log2 of the minimum display boost value for which the map is applied at all. This value also affects how much to apply the gain map based on the display boost. Must be 0.0 or greater. |
| `offsetHdr` | [`number`, `number`, `number`] | This is the offset to apply to the HDR pixel values during gain map generation and application. |
| `offsetSdr` | [`number`, `number`, `number`] | This is the offset to apply to the SDR pixel values during gain map generation and application |

#### Defined in

[src/types.ts:11](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L11)

___

### GainmapDecodingParameters

Ƭ **GainmapDecodingParameters**: `Object`

Parameters for decoding a Gainmap

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `maxDisplayBoost` | `number` | The maximum available boost supported by a display, at a given point in time. This value can change over time based on device settings and other factors, such as ambient light conditions, or how many bright pixels are on the screen. |

#### Defined in

[src/types.ts:100](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L100)

___

### GainmapEncodingParameters

Ƭ **GainmapEncodingParameters**: `Object`

Parameters used by content Creators in order to create a GainMap

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `gamma?` | [`number`, `number`, `number`] | This is the gamma to apply to the stored map values. Typically you can use a gamma of 1.0. You can use a different value if your gain map has a very uneven distribution of log_recovery(x, y) values. For example, this might apply if a gain map has a lot of detail just above SDR range (represented as small log_recovery(x, y) values), and a very large map_max_log2 for the top end of the HDR rendition's desired brightness (represented by large log_recovery(x, y) values). In this case, you can use a map_gamma higher than 1.0 so that recovery(x, y) can precisely encode the detail in both the low end and high end of log_recovery(x, y). |
| `maxContentBoost?` | `number` | This value lets the content creator constrain how much brighter an image can get, when shown on an HDR display, relative to the SDR rendition. This value is a constant for a particular image. For example, if the value is four, then for any given pixel, the linear luminance of the displayed HDR rendition must be, at the most, 4x the linear luminance of the SDR rendition. In practice, this means that the brighter parts of the scene can be shown up to 4x brighter. In practice, this value is typically greater than 1.0. Always greater than or equal to Min content boost. |
| `minContentBoost?` | `number` | This value lets the content creator constrain how much darker an image can get, when shown on an HDR display, relative to the SDR rendition. This value is a constant for a particular image. If, for example, the value is 0.5, then for any given pixel, the linear luminance of the displayed HDR rendition must be (at the least) 0.5x the linear luminance of the SDR rendition. In practice, this value is typically equal to or just less than 1.0. Always less than or equal to Max content boost. |

#### Defined in

[src/types.ts:65](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L65)

___

### GainmapEncodingResult

Ƭ **GainmapEncodingResult**: { `gainMap`: { `data`: `Uint8Array` ; `height`: `number` ; `width`: `number`  } ; `hdr`: { `data`: `Uint8Array` ; `height`: `number` ; `width`: `number`  } ; `sdr`: { `data`: `Uint8Array` ; `height`: `number` ; `width`: `number`  }  } & [`GainMapMetadata`](../wiki/index#gainmapmetadata)

#### Defined in

[src/types.ts:155](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L155)

___

### GainmapRawEncodingResult

Ƭ **GainmapRawEncodingResult**: { `gainMap`: `Uint8ClampedArray` ; `hdr`: { `data`: `Uint8Array` ; `height`: `number` ; `width`: `number`  } ; `sdr`: `Uint8ClampedArray`  } & [`GainMapMetadata`](../wiki/index#gainmapmetadata)

#### Defined in

[src/types.ts:184](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/types.ts#L184)

## Functions

### convertImageBufferToMimetype

▸ **convertImageBufferToMimetype**(`params`): `Promise`<{ `data`: `Uint8Array` = arrBuffer; `height`: `number` ; `width`: `number`  }\>

Converts a RAW RGBA image buffer into the provided `mimeType` using the provided `quality`

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`EncodeMimetypeParameters`](../wiki/index#encodemimetypeparameters) |

#### Returns

`Promise`<{ `data`: `Uint8Array` = arrBuffer; `height`: `number` ; `width`: `number`  }\>

#### Defined in

[src/encode-utils/encode-mimetype.ts:7](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/encode-utils/encode-mimetype.ts#L7)

___

### decode

▸ **decode**(`params`): `Uint16Array`

Decodes a Gainmap to a raw `Uint16Array` which can be used to popupate a `DataTexture`

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`DecodeToDataArrayParameters`](../wiki/index#decodetodataarrayparameters) |

#### Returns

`Uint16Array`

#### Defined in

[src/decode.ts:133](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/decode.ts#L133)

___

### decodeToRenderTarget

▸ **decodeToRenderTarget**(`params`): `Object`

Decodes a gainmap using a WebGLRenderTarget

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`DecodeToRenderTargetParameters`](../wiki/index#decodetorendertargetparameters) |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `material` | [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial) |
| `render` | () => `void` |
| `renderTarget` | `WebGLRenderTarget`<`Texture`\> |

#### Defined in

[src/decode.ts:55](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/decode.ts#L55)

___

### encode

▸ **encode**<`T`\>(`params`): `Promise`<`T` extends [`EncodeParametersWithMimetype`](../wiki/index#encodeparameterswithmimetype) ? [`GainmapEncodingResult`](../wiki/index#gainmapencodingresult) : [`GainmapRawEncodingResult`](../wiki/index#gainmaprawencodingresult)\>

Encodes a Gainmap starting from an HDR file.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`EncodeParameters`](../wiki/index#encodeparameters) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | `T` |

#### Returns

`Promise`<`T` extends [`EncodeParametersWithMimetype`](../wiki/index#encodeparameterswithmimetype) ? [`GainmapEncodingResult`](../wiki/index#gainmapencodingresult) : [`GainmapRawEncodingResult`](../wiki/index#gainmaprawencodingresult)\>

#### Defined in

[src/encode.ts:22](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/encode.ts#L22)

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
| `gamma` | [`number`, `number`, `number`] | This is the gamma to apply to the stored map values. Typically you can use a gamma of 1.0. You can use a different value if your gain map has a very uneven distribution of log_recovery(x, y) values. For example, this might apply if a gain map has a lot of detail just above SDR range (represented as small log_recovery(x, y) values), and a very large map_max_log2 for the top end of the HDR rendition's desired brightness (represented by large log_recovery(x, y) values). In this case, you can use a map_gamma higher than 1.0 so that recovery(x, y) can precisely encode the detail in both the low end and high end of log_recovery(x, y). |
| `hdrCapacityMax` | `number` | Stores the value of hdr_capacity_max. This is log2 of the maximum display boost value for which the map is applied completely. This value also affects how much to apply the gain map based on the display boost. Must be greater than hdrCapacityMin. Required. |
| `hdrCapacityMin` | `number` | This is log2 of the minimum display boost value for which the map is applied at all. This value also affects how much to apply the gain map based on the display boost. Must be 0.0 or greater. |
| `offsetHdr` | [`number`, `number`, `number`] | This is the offset to apply to the HDR pixel values during gain map generation and application. |
| `offsetSdr` | [`number`, `number`, `number`] | This is the offset to apply to the SDR pixel values during gain map generation and application |

#### Defined in

[src/encode-utils/encode-buffers.ts:14](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/encode-utils/encode-buffers.ts#L14)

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

#### Defined in

[src/encode-utils/render-sdr.ts:41](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/encode-utils/render-sdr.ts#L41)
