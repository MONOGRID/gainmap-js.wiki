[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / processImages

# Function: processImages()

> **processImages**(`sdrBuffer`, `gainMapBuffer?`, `imageOrientation?`): `Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

Defined in: [src/decode/shared/utils/create-textures.ts:23](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/utils/create-textures.ts#L23)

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
