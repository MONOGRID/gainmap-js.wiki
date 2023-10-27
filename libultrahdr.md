# Module: libultrahdr

## Table of contents

### Type Aliases

- [LibultraHDRModule](../wiki/libultrahdr#libultrahdrmodule)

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

[src/libultrahdr.ts:79](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/libultrahdr.ts#L79)

## Encoding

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

[src/libultrahdr.ts:31](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/libultrahdr.ts#L31)

## Other

### LibultraHDRModule

Ƭ **LibultraHDRModule**: `MainModule`

#### Defined in

[src/libultrahdr.ts:8](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/libultrahdr.ts#L8)

___

### getLibrary

▸ **getLibrary**(): `Promise`<`MainModule`\>

Instances the WASM module and returns it, only one module will be created upon multiple calls

#### Returns

`Promise`<`MainModule`\>

#### Defined in

[src/libultrahdr.ts:14](https://github.com/MONOGRID/gainmap-js/blob/168c96b/src/libultrahdr.ts#L14)
