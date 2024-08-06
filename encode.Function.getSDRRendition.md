[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / getSDRRendition

# Function: getSDRRendition()

> **getSDRRendition**(`hdrTexture`, `renderer`?, `toneMapping`?, `renderTargetOptions`?): [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1009`, [`SDRMaterial`](../wiki/encode.Class.SDRMaterial)\>

Renders an SDR Representation of an HDR Image

## Parameters

• **hdrTexture**: `DataTexture`

The HDR image to be rendered

• **renderer?**: `WebGLRenderer`

(optional) WebGLRenderer to use during the rendering, a disposable renderer will be create and destroyed if this is not provided.

• **toneMapping?**: `ToneMapping`

(optional) Tone mapping to be applied to the SDR Rendition

• **renderTargetOptions?**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

(optional) Options to use when creating the output renderTarget

## Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1009`, [`SDRMaterial`](../wiki/encode.Class.SDRMaterial)\>

## Throws

if the WebGLRenderer fails to render the SDR image

## Defined in

[src/encode/get-sdr-rendition.ts:25](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/get-sdr-rendition.ts#L25)
