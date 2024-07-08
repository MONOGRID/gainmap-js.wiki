[@monogrid/gainmap-js](../wiki/modules) / [libultrahdr](../wiki/libultrahdr) / decodeJPEGMetadata

# Function: ~~decodeJPEGMetadata()~~

> **decodeJPEGMetadata**(`file`): `Promise`\<`object`\>

## Parameters

• **file**: `Uint8Array`

A Jpeg file Uint8Array.

## Returns

`Promise`\<`object`\>

The decoded data

### ~~errorMessage~~

> **errorMessage**: `any`

### ~~gainMap~~

> **gainMap**: `any`

### ~~metadata~~

> **metadata**: `string` \| `Uint8ClampedArray` \| `Int8Array` \| `Uint8Array` \| `ArrayBuffer`

### ~~parsedMetadata~~

> **parsedMetadata**: [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Parsed metadata

### ~~sdr~~

> **sdr**: `any`

### ~~success~~

> **success**: `boolean`

## Defined in

[src/libultrahdr/decode-jpeg-metadata.ts:54](https://github.com/MONOGRID/gainmap-js/blob/ec183d8716573123923f246d3f13d400c4e17667/src/libultrahdr/decode-jpeg-metadata.ts#L54)
