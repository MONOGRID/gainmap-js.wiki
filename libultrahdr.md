# Module: libultrahdr

## Table of contents

### Interfaces

- [MainModule](../wiki/libultrahdr.MainModule)

### Type Aliases

- [JPEGRInfo](../wiki/libultrahdr#jpegrinfo)
- [UltraHDRMetadata](../wiki/libultrahdr#ultrahdrmetadata)
- [UltraHDRUnpacked](../wiki/libultrahdr#ultrahdrunpacked)

### Functions

- [getLibrary](../wiki/libultrahdr#getlibrary)

### Decoding

- [decodeJPEGMetadata](../wiki/libultrahdr#decodejpegmetadata)

### Encoding

- [encodeJPEGMetadata](../wiki/libultrahdr#encodejpegmetadata)

## Decoding

### decodeJPEGMetadata

▸ **decodeJPEGMetadata**(`file`): `Promise`<{ `errorMessage`: `any` ; `gainMap`: `any` ; `metadata`: `string` \| `Uint8ClampedArray` \| `Uint8Array` \| `ArrayBuffer` \| `Int8Array` ; `parsedMetadata`: [`GainMapMetadata`](../wiki/index#gainmapmetadata) ; `sdr`: `any` ; `success`: `boolean`  }\>

Decodes a JPEG file with an embedded Gainmap and XMP Metadata (aka JPEG-R)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `file` | `Uint8Array` | A Jpeg file Uint8Array. |

#### Returns

`Promise`<{ `errorMessage`: `any` ; `gainMap`: `any` ; `metadata`: `string` \| `Uint8ClampedArray` \| `Uint8Array` \| `ArrayBuffer` \| `Int8Array` ; `parsedMetadata`: [`GainMapMetadata`](../wiki/index#gainmapmetadata) ; `sdr`: `any` ; `success`: `boolean`  }\>

The decoded data

**`Throws`**

if the provided file cannot be parsed or does not contain a valid Gainmap

#### Defined in

[src/libultrahdr.ts:79](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/libultrahdr.ts#L79)

## Encoding

### encodeJPEGMetadata

▸ **encodeJPEGMetadata**(`encodingResult`): `Promise`<`Uint8Array`\>

Encapsulates a Gainmap into a single JPEG file (aka: JPEG-R) with the base map
as the sdr visualization and the gainMap encoded into a MPF (Multi-Picture Format) tag.

#### Parameters

| Name | Type |
| :------ | :------ |
| `encodingResult` | [`CompressedEncodingResult`](../wiki/index#compressedencodingresult) |

#### Returns

`Promise`<`Uint8Array`\>

an Uint8Array representing a JPEG-R file

#### Defined in

[src/libultrahdr.ts:31](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/libultrahdr.ts#L31)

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

___

### getLibrary

▸ **getLibrary**(): `Promise`<[`MainModule`](../wiki/libultrahdr.MainModule)\>

Instances the WASM module and returns it, only one module will be created upon multiple calls

#### Returns

`Promise`<[`MainModule`](../wiki/libultrahdr.MainModule)\>

#### Defined in

[src/libultrahdr.ts:14](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/libultrahdr.ts#L14)
