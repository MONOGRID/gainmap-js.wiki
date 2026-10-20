[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / HDRInput

# Type Alias: HDRInput

> **HDRInput** = `Texture` \| `Node`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:26](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/encode/webgpu/nodes/SDRRenditionNode.ts#L26)

HDR input of the encoder: a texture or any TSL node returning a linear HDR color (vec3 or vec4)

Nodes are evaluated on a full screen quad, `uv()` spans the whole output image.
