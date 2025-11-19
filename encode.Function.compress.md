[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / compress

# Function: compress()

> **compress**(`params`): `Promise`\<[`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)\>

Defined in: [src/encode/compress.ts:40](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/encode/compress.ts#L40)

Converts a RAW RGBA image buffer into the provided `mimeType` using the provided `quality`

## Parameters

### params

[`CompressParameters`](../wiki/encode.TypeAlias.CompressParameters)

## Returns

`Promise`\<[`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)\>

## Throws

if the browser does not support [createImageBitmap](https://caniuse.com/createimagebitmap)

## Throws

if the provided source image cannot be decoded

## Throws

if the function fails to create a canvas context
