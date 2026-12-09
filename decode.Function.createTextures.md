[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createTextures

# Function: createTextures()

> **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/utils/create-textures.ts:59](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/utils/create-textures.ts#L59)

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
