[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / EncodingParametersBase

# Type alias: EncodingParametersBase

> **EncodingParametersBase**: [`GainmapEncodingParameters`](../wiki/encode.Type.GainmapEncodingParameters) & `object`

Parameters used to Encode a GainMap

## Type declaration

### image

> **image**: `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture`

Input image for encoding, must be an HDR image

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.Type.QuadRendererTextureOptions)

Options to use when creating the output renderTarget

### renderer?

> `optional` **renderer**: `WebGLRenderer`

Optional WebGLRenderer

#### Remarks

will be created and destroyed on demand if not provided.

### toneMapping?

> `optional` **toneMapping**: `ToneMapping`

Optional tone mapping to apply to the SDR Rendition

#### Default Value

`ACESFilmicToneMapping`

## Source

[src/encode/types.ts:73](https://github.com/MONOGRID/gainmap-js/blob/c82cc167d369b1fc7ec6cf4e30a7e110cf41ce6c/src/encode/types.ts#L73)
