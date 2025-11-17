[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / extractGainmapFromJPEG

# Function: extractGainmapFromJPEG()

> **extractGainmapFromJPEG**(`jpegFile`): `Promise`\<\{ `gainMap`: `Uint8Array`\<`ArrayBuffer`\>; `metadata`: [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata); `sdr`: `Uint8Array`\<`ArrayBuffer`\>; \}\>

Defined in: [src/decode/shared/extract.ts:25](https://github.com/MONOGRID/gainmap-js/blob/49da929164c38265bd9ed97b332ea3d85aaa0e5e/src/decode/shared/extract.ts#L25)

Extracts XMP Metadata and the gain map recovery image
from a single JPEG file.

## Parameters

### jpegFile

`Uint8Array`\<`ArrayBuffer`\>

an `Uint8Array` containing and encoded JPEG file

## Returns

`Promise`\<\{ `gainMap`: `Uint8Array`\<`ArrayBuffer`\>; `metadata`: [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata); `sdr`: `Uint8Array`\<`ArrayBuffer`\>; \}\>

an sdr `Uint8Array` compressed in JPEG, a gainMap `Uint8Array` compressed in JPEG and the XMP parsed XMP metadata

## Throws

Error if XMP Metadata is not found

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
