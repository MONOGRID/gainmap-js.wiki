[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / compress

# Function: compress()

> **compress**(`params`): `Promise`\<[`CompressedImage`](../wiki/encode.Type.CompressedImage)\>

Converts a RAW RGBA image buffer into the provided `mimeType` using the provided `quality`

## Parameters

• **params**: [`CompressParameters`](../wiki/encode.Type.CompressParameters)

## Returns

`Promise`\<[`CompressedImage`](../wiki/encode.Type.CompressedImage)\>

## Throws

if the browser does not support [createImageBitmap](https://caniuse.com/createimagebitmap)

## Throws

if the provided source image cannot be decoded

## Throws

if the function fails to create a canvas context

## Source

[src/encode/compress.ts:40](https://github.com/MONOGRID/gainmap-js/blob/c82cc167d369b1fc7ec6cf4e30a7e110cf41ce6c/src/encode/compress.ts#L40)
