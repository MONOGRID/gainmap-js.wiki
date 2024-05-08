[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / extractGainmapFromJPEG

# Function: extractGainmapFromJPEG()

> **extractGainmapFromJPEG**(`jpegFile`): `Promise`\<`object`\>

Extracts XMP Metadata and the gain map recovery image
from a single JPEG file.

## Parameters

• **jpegFile**: `Uint8Array`

an `Uint8Array` containing and encoded JPEG file

## Returns

`Promise`\<`object`\>

an sdr `Uint8Array` compressed in JPEG, a gainMap `Uint8Array` compressed in JPEG and the XMP parsed XMP metadata

### gainMap

> **gainMap**: `Uint8Array`

### metadata

> **metadata**: [`GainMapMetadata`](../wiki/core.Type.GainMapMetadata)

### sdr

> **sdr**: `Uint8Array`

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

## Source

[src/decode/extract.ts:25](https://github.com/MONOGRID/gainmap-js/blob/c82cc167d369b1fc7ec6cf4e30a7e110cf41ce6c/src/decode/extract.ts#L25)
