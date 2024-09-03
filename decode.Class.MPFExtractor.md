[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / MPFExtractor

# Class: MPFExtractor

MPF Extractor (Multi Picture Format Extractor)
By Henrik S Nilsson 2019

Extracts images stored in images based on the MPF format (found here: https://www.cipa.jp/e/std/std-sec.html
under "CIPA DC-007-Translation-2021 Multi-Picture Format"

Overly commented, and without intention of being complete or production ready.
Created to extract depth maps from iPhone images, and to learn about image metadata.
Kudos to: Phil Harvey (exiftool), Jaume Sanchez (android-lens-blur-depth-extractor)

## Constructors

### new MPFExtractor()

> **new MPFExtractor**(`options`?): [`MPFExtractor`](../wiki/decode.Class.MPFExtractor)

#### Parameters

• **options?**: `Partial`\<[`MPFExtractorOptions`](../wiki/decode.TypeAlias.MPFExtractorOptions)\>

#### Returns

[`MPFExtractor`](../wiki/decode.Class.MPFExtractor)

#### Defined in

[src/decode/utils/MPFExtractor.ts:31](https://github.com/MONOGRID/gainmap-js/blob/466917b6b04cdb679f3f7049001334a7d8946a4a/src/decode/utils/MPFExtractor.ts#L31)

## Properties

### options

> **options**: [`MPFExtractorOptions`](../wiki/decode.TypeAlias.MPFExtractorOptions)

#### Defined in

[src/decode/utils/MPFExtractor.ts:29](https://github.com/MONOGRID/gainmap-js/blob/466917b6b04cdb679f3f7049001334a7d8946a4a/src/decode/utils/MPFExtractor.ts#L29)

## Methods

### extract()

> **extract**(`imageArrayBuffer`): `Promise`\<`Blob`[]\>

#### Parameters

• **imageArrayBuffer**: `Uint8Array`

#### Returns

`Promise`\<`Blob`[]\>

#### Defined in

[src/decode/utils/MPFExtractor.ts:39](https://github.com/MONOGRID/gainmap-js/blob/466917b6b04cdb679f3f7049001334a7d8946a4a/src/decode/utils/MPFExtractor.ts#L39)
