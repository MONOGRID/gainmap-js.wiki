[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / gainMapEncoder

# Function: gainMapEncoder()

> **gainMapEncoder**(`sdr`, `params?`): [`GainMapEncoderNode`](../wiki/encode.webgpu.Class.GainMapEncoderNode) & `NodeClass`\<`NodeClassEventMap`\> & `NodeElements` & `object`

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:194](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L194)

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
