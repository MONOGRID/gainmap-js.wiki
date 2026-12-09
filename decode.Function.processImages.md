[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / processImages

# Function: processImages()

> **processImages**(`sdrBuffer`, `gainMapBuffer?`, `imageOrientation?`): `Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

Defined in: [src/decode/shared/utils/create-textures.ts:23](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/utils/create-textures.ts#L23)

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
