[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / gainMapEncoder

# Function: gainMapEncoder()

> **gainMapEncoder**(`sdr`, `params?`): [`GainMapEncoderNode`](../wiki/encode.webgpu.Class.GainMapEncoderNode) & `NodeClass`\<`NodeClassEventMap`\> & `NodeElements` & `object`

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:188](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L188)

TSL function creating a [GainMapEncoderNode](../wiki/encode.webgpu.Class.GainMapEncoderNode)

## Parameters

### sdr

[`SDRRenditionNode`](../wiki/encode.webgpu.Class.SDRRenditionNode)

the SDR rendition, its HDR input is the HDR input of the gain map

### params?

`Partial`\<[`GainmapEncodingParameters`](../wiki/encode.TypeAlias.GainmapEncodingParameters)\>

encoding parameters

## Returns

[`GainMapEncoderNode`](../wiki/encode.webgpu.Class.GainMapEncoderNode) & `NodeClass`\<`NodeClassEventMap`\> & `NodeElements` & `object`
