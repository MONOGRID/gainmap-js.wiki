[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / processImages

# Function: processImages()

> **processImages**(`sdrBuffer`, `gainMapBuffer?`, `imageOrientation?`): `Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

Defined in: [src/decode/shared/utils/create-textures.ts:23](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/shared/utils/create-textures.ts#L23)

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
