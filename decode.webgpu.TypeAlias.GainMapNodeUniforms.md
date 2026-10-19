[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / GainMapNodeUniforms

# Type Alias: GainMapNodeUniforms

> **GainMapNodeUniforms** = `object`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:29](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L29)

Textures and uniforms driving a [GainMapNode](../wiki/decode.webgpu.Class.GainMapNode) decode

## Properties

### gainMap

> **gainMap**: `TextureNode`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:31](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L31)

***

### gainMapMax

> **gainMapMax**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:36](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L36)

***

### gainMapMin

> **gainMapMin**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:35](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L35)

***

### gamma

> **gamma**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:32](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L32)

***

### hdrCapacityMax

> **hdrCapacityMax**: `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:38](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L38)

***

### hdrCapacityMin

> **hdrCapacityMin**: `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:37](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L37)

***

### maxDisplayBoost

> **maxDisplayBoost**: `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:39](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L39)

***

### offsetHdr

> **offsetHdr**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:34](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L34)

***

### offsetSdr

> **offsetSdr**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:33](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L33)

***

### sdr

> **sdr**: `TextureNode`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:30](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgpu/nodes/GainMapNode.ts#L30)
