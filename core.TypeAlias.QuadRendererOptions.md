[@monogrid/gainmap-js](../wiki/modules) / [core](../wiki/core) / QuadRendererOptions

# Type Alias: QuadRendererOptions\<TType, TMaterial\>

> **QuadRendererOptions**\<`TType`, `TMaterial`\>: `object`

## Type Parameters

• **TType** *extends* `TextureDataType`

• **TMaterial** *extends* `Material`

## Type declaration

### colorSpace

> **colorSpace**: `ColorSpace`

ColorSpace of the renderTarget

### height

> **height**: `number`

height of the renderTarget

### material

> **material**: `TMaterial`

material to use for rendering

### renderTargetOptions?

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

Additional renderTarget options

### renderer?

> `optional` **renderer**: `WebGLRenderer`

Renderer instance to use

### type

> **type**: `TType`

TextureDataType of the renderTarget

### width

> **width**: `number`

Width of the render target

## Defined in

[src/core/QuadRenderer.ts:48](https://github.com/MONOGRID/gainmap-js/blob/466917b6b04cdb679f3f7049001334a7d8946a4a/src/core/QuadRenderer.ts#L48)
