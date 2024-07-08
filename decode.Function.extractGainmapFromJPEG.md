[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / extractGainmapFromJPEG

# Function: extractGainmapFromJPEG()

> **extractGainmapFromJPEG**(`jpegFile`): `Promise`\<`object`\>

## Parameters

• **jpegFile**: `Uint8Array`

an `Uint8Array` containing and encoded JPEG file

## Returns

`Promise`\<`object`\>

an sdr `Uint8Array` compressed in JPEG, a gainMap `Uint8Array` compressed in JPEG and the XMP parsed XMP metadata

### gainMap

> **gainMap**: `Uint8Array`

### metadata

> **metadata**: [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

### sdr

> **sdr**: `Uint8Array`

## Defined in

[src/decode/extract.ts:25](https://github.com/MONOGRID/gainmap-js/blob/ec183d8716573123923f246d3f13d400c4e17667/src/decode/extract.ts#L25)
