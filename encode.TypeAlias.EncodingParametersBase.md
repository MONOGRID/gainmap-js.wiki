[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / EncodingParametersBase

# Type Alias: EncodingParametersBase

> **EncodingParametersBase** = [`GainmapEncodingParameters`](../wiki/encode.TypeAlias.GainmapEncodingParameters) & `object`

Defined in: [src/encode/types.ts:70](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/types.ts#L70)

Parameters used to Encode a GainMap

## Type Declaration

### image

> **image**: `DataTextureLoaderTexData` \| `DataTexture`

Input image for encoding, must be an HDR image

### renderer?

> `optional` **renderer**: `WebGLRenderer`

Optional WebGLRenderer

#### Remarks

will be created and destroyed on demand if not provided.

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Options to use when creating the output renderTarget

### toneMapping?

> `optional` **toneMapping**: `ToneMapping`

Optional tone mapping to apply to the SDR Rendition

#### Default Value

`ACESFilmicToneMapping`
