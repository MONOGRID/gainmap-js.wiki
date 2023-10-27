# Module: libultrahdr

## Table of contents

### Type Aliases

- [LibultraHDRModule](../wiki/libultrahdr#libultrahdrmodule)

### Functions

- [decodeJPEGMetadata](../wiki/libultrahdr#decodejpegmetadata)
- [encodeJPEGMetadata](../wiki/libultrahdr#encodejpegmetadata)
- [getLibrary](../wiki/libultrahdr#getlibrary)

## Type Aliases

### LibultraHDRModule

Ƭ **LibultraHDRModule**: `MainModule`

#### Defined in

[src/libultrahdr.ts:8](https://github.com/MONOGRID/gainmap-js/blob/3016cee/src/libultrahdr.ts#L8)

## Functions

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

#### Defined in

[src/libultrahdr.ts:73](https://github.com/MONOGRID/gainmap-js/blob/3016cee/src/libultrahdr.ts#L73)

___

### encodeJPEGMetadata

▸ **encodeJPEGMetadata**(`encodingResult`): `Promise`<`Uint8Array`\>

Encapsulates a Gainmap into a single JPEG file (aka: JPEG-R) with the base map
as the sdr visualization and the gainMap encoded into a MPF (Multi-Picture Format) tag.

#### Parameters

| Name | Type |
| :------ | :------ |
| `encodingResult` | [`GainmapEncodingResult`](../wiki/index#gainmapencodingresult) |

#### Returns

`Promise`<`Uint8Array`\>

an Uint8Array representing a JPEG-R file

#### Defined in

[src/libultrahdr.ts:28](https://github.com/MONOGRID/gainmap-js/blob/3016cee/src/libultrahdr.ts#L28)

___

### getLibrary

▸ **getLibrary**(): `Promise`<`MainModule`\>

Instances the WASM module and returns it, only one module will be created upon multiple calls

#### Returns

`Promise`<`MainModule`\>

#### Defined in

[src/libultrahdr.ts:14](https://github.com/MONOGRID/gainmap-js/blob/3016cee/src/libultrahdr.ts#L14)
