[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / HDRInput

# Type Alias: HDRInput

> **HDRInput** = `Texture` \| `Node`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:26](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/encode/webgpu/nodes/SDRRenditionNode.ts#L26)

HDR input of the encoder: a texture or any TSL node returning a linear HDR color (vec3 or vec4)

Nodes are evaluated on a full screen quad, `uv()` spans the whole output image.
