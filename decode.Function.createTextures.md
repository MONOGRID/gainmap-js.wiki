[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createTextures

# Function: createTextures()

> **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/utils/create-textures.ts:59](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/shared/utils/create-textures.ts#L59)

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
