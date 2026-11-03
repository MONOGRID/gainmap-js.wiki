[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / gainMapEncoder

# Function: gainMapEncoder()

> **gainMapEncoder**(`sdr`, `params?`): [`GainMapEncoderNode`](../wiki/encode.webgpu.Class.GainMapEncoderNode) & `NodeClass`\<`NodeClassEventMap`\> & `NodeElements` & `object`

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:194](https://github.com/MONOGRID/gainmap-js/blob/e91eafd0d3c30a77250bff2c1c0c35d6220985ff/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L194)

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
