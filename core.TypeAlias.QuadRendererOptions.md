[@monogrid/gainmap-js](../wiki/modules) / [core](../wiki/core) / QuadRendererOptions

# Type Alias: QuadRendererOptions\<TType, TMaterial\>

> **QuadRendererOptions**\<`TType`, `TMaterial`\> = `object`

Defined in: [src/core/QuadRenderer.ts:60](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/QuadRenderer.ts#L60)

## Type Parameters

### TType

`TType` *extends* `TextureDataType`

### TMaterial

`TMaterial` *extends* `Material`

## Properties

### colorSpace

> **colorSpace**: `ColorSpace`

Defined in: [src/core/QuadRenderer.ts:76](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/QuadRenderer.ts#L76)

ColorSpace of the renderTarget

***

### height

> **height**: `number`

Defined in: [src/core/QuadRenderer.ts:68](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/QuadRenderer.ts#L68)

height of the renderTarget

***

### material

> **material**: `TMaterial`

Defined in: [src/core/QuadRenderer.ts:80](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/QuadRenderer.ts#L80)

material to use for rendering

***

### renderer?

> `optional` **renderer?**: `WebGLRenderer`

Defined in: [src/core/QuadRenderer.ts:84](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/QuadRenderer.ts#L84)

Renderer instance to use

***

### renderTargetOptions?

> `optional` **renderTargetOptions?**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Defined in: [src/core/QuadRenderer.ts:88](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/QuadRenderer.ts#L88)

Additional renderTarget options

***

### type

> **type**: `TType`

Defined in: [src/core/QuadRenderer.ts:72](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/QuadRenderer.ts#L72)

TextureDataType of the renderTarget

***

### width

> **width**: `number`

Defined in: [src/core/QuadRenderer.ts:64](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/QuadRenderer.ts#L64)

Width of the render target
