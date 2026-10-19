[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / processImages

# Function: processImages()

> **processImages**(`sdrBuffer`, `gainMapBuffer?`, `imageOrientation?`): `Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

Defined in: [src/decode/shared/utils/create-textures.ts:23](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/shared/utils/create-textures.ts#L23)

Decodes the SDR and (optional) gain map JPEG buffers into images

## Parameters

### sdrBuffer

`ArrayBuffer`

### gainMapBuffer?

`ArrayBuffer`

### imageOrientation?

`"flipY"` \| `"from-image"`

## Returns

`Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>
