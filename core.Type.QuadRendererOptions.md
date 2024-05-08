[@monogrid/gainmap-js](../wiki/modules) / [core](../wiki/core) / QuadRendererOptions

# Type alias: QuadRendererOptions\<TType, TMaterial\>

> **QuadRendererOptions**\<`TType`, `TMaterial`\>: `object`

## Type parameters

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

> `optional` **renderTargetOptions**: [`QuadRendererTextureOptions`](../wiki/core.Type.QuadRendererTextureOptions)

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

## Source

[src/core/QuadRenderer.ts:47](https://github.com/MONOGRID/gainmap-js/blob/c82cc167d369b1fc7ec6cf4e30a7e110cf41ce6c/src/core/QuadRenderer.ts#L47)
