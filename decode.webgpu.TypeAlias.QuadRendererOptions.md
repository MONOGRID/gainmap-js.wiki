[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / QuadRendererOptions

# Type Alias: QuadRendererOptions\<TType, TMaterial\>

> **QuadRendererOptions**\<`TType`, `TMaterial`\> = `object`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:58](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/core/QuadRenderer.ts#L58)

## Type Parameters

### TType

`TType` *extends* `TextureDataType`

### TMaterial

`TMaterial` *extends* `Material`

## Properties

### colorSpace

> **colorSpace**: `ColorSpace`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:74](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/core/QuadRenderer.ts#L74)

ColorSpace of the renderTarget

***

### height

> **height**: `number`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:66](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/core/QuadRenderer.ts#L66)

height of the renderTarget

***

### material

> **material**: `TMaterial`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:78](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/core/QuadRenderer.ts#L78)

material to use for rendering

***

### renderer?

> `optional` **renderer?**: `WebGPURenderer`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:82](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/core/QuadRenderer.ts#L82)

Renderer instance to use

***

### renderTargetOptions?

> `optional` **renderTargetOptions?**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:86](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/core/QuadRenderer.ts#L86)

Additional renderTarget options

***

### type

> **type**: `TType`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:70](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/core/QuadRenderer.ts#L70)

TextureDataType of the renderTarget

***

### width

> **width**: `number`

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:62](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/core/QuadRenderer.ts#L62)

Width of the render target
