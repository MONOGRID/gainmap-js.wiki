[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / MPFExtractor

# Class: MPFExtractor

Defined in: [src/decode/shared/utils/MPFExtractor.ts:28](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/decode/shared/utils/MPFExtractor.ts#L28)

MPF Extractor (Multi Picture Format Extractor)
By Henrik S Nilsson 2019

Extracts images stored in images based on the MPF format (found here: https://www.cipa.jp/e/std/std-sec.html
under "CIPA DC-007-Translation-2021 Multi-Picture Format"

Overly commented, and without intention of being complete or production ready.
Created to extract depth maps from iPhone images, and to learn about image metadata.
Kudos to: Phil Harvey (exiftool), Jaume Sanchez (android-lens-blur-depth-extractor)

## Constructors

### Constructor

> **new MPFExtractor**(`options?`): `MPFExtractor`

Defined in: [src/decode/shared/utils/MPFExtractor.ts:31](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/decode/shared/utils/MPFExtractor.ts#L31)

#### Parameters

##### options?

`Partial`\<[`MPFExtractorOptions`](../wiki/decode.TypeAlias.MPFExtractorOptions)\>

#### Returns

`MPFExtractor`

## Properties

### options

> **options**: [`MPFExtractorOptions`](../wiki/decode.TypeAlias.MPFExtractorOptions)

Defined in: [src/decode/shared/utils/MPFExtractor.ts:29](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/decode/shared/utils/MPFExtractor.ts#L29)

## Methods

### extract()

> **extract**(`imageArrayBuffer`): `Promise`\<`Blob`[]\>

Defined in: [src/decode/shared/utils/MPFExtractor.ts:39](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/decode/shared/utils/MPFExtractor.ts#L39)

#### Parameters

##### imageArrayBuffer

`Uint8Array`\<`ArrayBuffer`\>

#### Returns

`Promise`\<`Blob`[]\>
