[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / GainMapEncoderCompressedResult

# Type Alias: GainMapEncoderCompressedResult

> **GainMapEncoderCompressedResult** = [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata) & `object`

Defined in: [src/encode/webgpu/GainMapEncoder.ts:49](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/encode/webgpu/GainMapEncoder.ts#L49)

Compressed result of a [GainMapEncoder](../wiki/encode.webgpu.Class.GainMapEncoder),
can be passed as is to `encodeJPEGMetadata` when compressed as `image/jpeg`

## Type Declaration

### gainMap

> **gainMap**: [`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)

### rawGainMap

> **rawGainMap**: `Uint8ClampedArray`

### rawSDR

> **rawSDR**: `Uint8ClampedArray`

### sdr

> **sdr**: [`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)
