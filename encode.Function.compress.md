[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / compress

# Function: compress()

> **compress**(`params`): `Promise`\<[`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)\>

Converts a RAW RGBA image buffer into the provided `mimeType` using the provided `quality`

## Parameters

• **params**: [`CompressParameters`](../wiki/encode.TypeAlias.CompressParameters)

## Returns

`Promise`\<[`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)\>

## Throws

if the browser does not support [createImageBitmap](https://caniuse.com/createimagebitmap)

## Throws

if the provided source image cannot be decoded

## Throws

if the function fails to create a canvas context

## Defined in

[src/encode/compress.ts:40](https://github.com/MONOGRID/gainmap-js/blob/b81d71a8fd48726885d12887debb6f45e530414e/src/encode/compress.ts#L40)
