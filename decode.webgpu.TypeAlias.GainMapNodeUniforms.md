[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / GainMapNodeUniforms

# Type Alias: GainMapNodeUniforms

> **GainMapNodeUniforms** = `object`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:26](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L26)

Textures and uniforms driving a [GainMapNode](../wiki/decode.webgpu.Class.GainMapNode) decode

## Properties

### gainMap

> **gainMap**: `TextureNode`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:28](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L28)

***

### gainMapMax

> **gainMapMax**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:33](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L33)

***

### gainMapMin

> **gainMapMin**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:32](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L32)

***

### gamma

> **gamma**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:29](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L29)

***

### hdrCapacityMax

> **hdrCapacityMax**: `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:35](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L35)

***

### hdrCapacityMin

> **hdrCapacityMin**: `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:34](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L34)

***

### maxDisplayBoost

> **maxDisplayBoost**: `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:36](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L36)

***

### offsetHdr

> **offsetHdr**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:31](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L31)

***

### offsetSdr

> **offsetSdr**: `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:30](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L30)

***

### sdr

> **sdr**: `TextureNode`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:27](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/decode/webgpu/nodes/GainMapNode.ts#L27)
