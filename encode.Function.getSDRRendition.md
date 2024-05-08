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

• **renderTargetOptions?**: [`QuadRendererTextureOptions`](../wiki/core.Type.QuadRendererTextureOptions)

(optional) Options to use when creating the output renderTarget

## Returns

[`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1009`, [`SDRMaterial`](../wiki/encode.Class.SDRMaterial)\>

## Throws

if the WebGLRenderer fails to render the SDR image

## Source

[src/encode/get-sdr-rendition.ts:25](https://github.com/MONOGRID/gainmap-js/blob/c82cc167d369b1fc7ec6cf4e30a7e110cf41ce6c/src/encode/get-sdr-rendition.ts#L25)
