[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / EncodingParametersBase

# Type Alias: EncodingParametersBase

> **EncodingParametersBase** = [`GainmapEncodingParameters`](../wiki/encode.TypeAlias.GainmapEncodingParameters) & `object`

Defined in: [src/encode/types.ts:73](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/types.ts#L73)

Parameters used to Encode a GainMap

## Type Declaration

### image

> **image**: `EXR` \| `RGBE` \| `HDR` \| `DataTexture`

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
