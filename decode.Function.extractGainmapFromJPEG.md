[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / extractGainmapFromJPEG

# Function: extractGainmapFromJPEG()

> **extractGainmapFromJPEG**(`jpegFile`): `Promise`\<\{ `gainMap`: `Uint8Array`\<`ArrayBuffer`\>; `metadata`: [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata); `sdr`: `Uint8Array`\<`ArrayBuffer`\>; \}\>

Defined in: [src/decode/shared/extract.ts:28](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/shared/extract.ts#L28)

Extracts gain map metadata and the gain map recovery image
from a single JPEG file.

ISO 21496-1 metadata is preferred when present, XMP (Ultra HDR / Adobe hdrgm) is used as fallback.

## Parameters

### jpegFile

`Uint8Array`\<`ArrayBuffer`\>

an `Uint8Array` containing and encoded JPEG file

## Returns

`Promise`\<\{ `gainMap`: `Uint8Array`\<`ArrayBuffer`\>; `metadata`: [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata); `sdr`: `Uint8Array`\<`ArrayBuffer`\>; \}\>

an sdr `Uint8Array` compressed in JPEG, a gainMap `Uint8Array` compressed in JPEG and the parsed metadata

## Throws

Error if neither ISO 21496-1 nor XMP Metadata is found

## Throws

Error if Gain map image is not found

## Example

```ts
import { FileLoader } from 'three'
import { extractGainmapFromJPEG } from '@monogrid/gainmap-js'

const jpegFile = await new FileLoader()
 .setResponseType('arraybuffer')
 .loadAsync('image.jpg')

const { sdr, gainMap, metadata } = extractGainmapFromJPEG(jpegFile)
```
