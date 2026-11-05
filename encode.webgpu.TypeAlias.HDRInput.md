[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / HDRInput

# Type Alias: HDRInput

> **HDRInput** = `Texture` \| `Node`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:26](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/encode/webgpu/nodes/SDRRenditionNode.ts#L26)

HDR input of the encoder: a texture or any TSL node returning a linear HDR color (vec3 or vec4)

Nodes are evaluated on a full screen quad, `uv()` spans the whole output image.
