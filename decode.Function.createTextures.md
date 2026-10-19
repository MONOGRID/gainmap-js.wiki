[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createTextures

# Function: createTextures()

> **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/utils/create-textures.ts:59](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/shared/utils/create-textures.ts#L59)

Creates the SDR (sRGB) and gain map (linear) textures from decoded images

## Parameters

### sdrImage

`HTMLImageElement` \| `ImageBitmap`

### gainMapImage

`HTMLImageElement` \| `ImageBitmap` \| `undefined`

### needsFlip

`boolean`

## Returns

`object`

### gainMap

> **gainMap**: `Texture`

### sdr

> **sdr**: `Texture`
