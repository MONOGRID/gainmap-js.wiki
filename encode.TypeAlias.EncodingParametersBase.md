[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / EncodingParametersBase

# Type Alias: EncodingParametersBase

> **EncodingParametersBase**: [`GainmapEncodingParameters`](../wiki/encode.TypeAlias.GainmapEncodingParameters) & `object`

Parameters used to Encode a GainMap

## Type declaration

### image

> **image**: `EXR` \| `RGBE` \| `LogLuv` \| `DataTexture`

Input image for encoding, must be an HDR image

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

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

## Defined in

[src/encode/types.ts:73](https://github.com/MONOGRID/gainmap-js/blob/f0845df80967eaab128a2fd9b7c0dd103f6797ff/src/encode/types.ts#L73)
