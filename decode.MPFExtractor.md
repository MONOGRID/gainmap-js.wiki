# Class: MPFExtractor

[decode](../wiki/decode).MPFExtractor

MPF Extractor (Multi Picture Format Extractor)
By Henrik S Nilsson 2019

Extracts images stored in images based on the MPF format (found here: https://www.cipa.jp/e/std/std-sec.html
under "CIPA DC-007-Translation-2021 Multi-Picture Format"

Overly commented, and without intention of being complete or production ready.
Created to extract depth maps from iPhone images, and to learn about image metadata.
Kudos to: Phil Harvey (exiftool), Jaume Sanchez (android-lens-blur-depth-extractor)

## Table of contents

### Constructors

- [constructor](../wiki/decode.MPFExtractor#constructor)

### Properties

- [options](../wiki/decode.MPFExtractor#options)

### Methods

- [extract](../wiki/decode.MPFExtractor#extract)

## Constructors

### constructor

• **new MPFExtractor**(`options?`): [`MPFExtractor`](../wiki/decode.MPFExtractor)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`\<[`MPFExtractorOptions`](../wiki/decode#mpfextractoroptions)\> |

#### Returns

[`MPFExtractor`](../wiki/decode.MPFExtractor)

#### Defined in

[src/decode/utils/MPFExtractor.ts:31](https://github.com/MONOGRID/gainmap-js/blob/0f64a04/src/decode/utils/MPFExtractor.ts#L31)

## Properties

### options

• **options**: [`MPFExtractorOptions`](../wiki/decode#mpfextractoroptions)

#### Defined in

[src/decode/utils/MPFExtractor.ts:29](https://github.com/MONOGRID/gainmap-js/blob/0f64a04/src/decode/utils/MPFExtractor.ts#L29)

## Methods

### extract

▸ **extract**(`imageArrayBuffer`): `Promise`\<`Blob`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `imageArrayBuffer` | `Uint8Array` |

#### Returns

`Promise`\<`Blob`[]\>

#### Defined in

[src/decode/utils/MPFExtractor.ts:39](https://github.com/MONOGRID/gainmap-js/blob/0f64a04/src/decode/utils/MPFExtractor.ts#L39)
