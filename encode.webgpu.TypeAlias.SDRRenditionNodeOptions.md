[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / SDRRenditionNodeOptions

# Type Alias: SDRRenditionNodeOptions

> **SDRRenditionNodeOptions** = `object`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:34](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/SDRRenditionNode.ts#L34)

Options of a [SDRRenditionNode](../wiki/encode.webgpu.Class.SDRRenditionNode)

## Properties

### height?

> `optional` **height?**: `number`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:49](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/SDRRenditionNode.ts#L49)

Height of the output, required when the HDR input is a generic node
(textures and texture nodes provide their own size)

***

### toneMapping?

> `optional` **toneMapping?**: `ToneMapping`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:39](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/SDRRenditionNode.ts#L39)

Tone mapping applied to the SDR rendition

#### Default Value

`ACESFilmicToneMapping`

***

### width?

> `optional` **width?**: `number`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:44](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/SDRRenditionNode.ts#L44)

Width of the output, required when the HDR input is a generic node
(textures and texture nodes provide their own size)
