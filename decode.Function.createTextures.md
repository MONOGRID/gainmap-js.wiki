[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createTextures

# Function: createTextures()

> **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/utils/create-textures.ts:59](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/decode/shared/utils/create-textures.ts#L59)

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
