[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / createTextures

# Function: createTextures()

> **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/utils/create-textures.ts:59](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/shared/utils/create-textures.ts#L59)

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
