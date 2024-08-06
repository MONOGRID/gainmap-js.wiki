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

[src/encode/compress.ts:40](https://github.com/MONOGRID/gainmap-js/blob/f0845df80967eaab128a2fd9b7c0dd103f6797ff/src/encode/compress.ts#L40)
