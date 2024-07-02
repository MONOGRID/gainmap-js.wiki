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

[src/decode/extract.ts:25](https://github.com/MONOGRID/gainmap-js/blob/c0b6363a5df04ab8aee0475c51153bddf67482ba/src/decode/extract.ts#L25)
