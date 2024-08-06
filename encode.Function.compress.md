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

[src/encode/compress.ts:40](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/compress.ts#L40)
