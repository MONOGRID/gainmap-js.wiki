[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / EncodingParametersWithCompression

# Type Alias: EncodingParametersWithCompression

> **EncodingParametersWithCompression** = [`EncodingParametersBase`](../wiki/encode.TypeAlias.EncodingParametersBase) & [`CompressOptions`](../wiki/encode.TypeAlias.CompressOptions) & `object`

Defined in: [src/encode/types.ts:179](https://github.com/MONOGRID/gainmap-js/blob/6570966b3c16dc86d68a1f9848d7683bbef9e206/src/encode/types.ts#L179)

Additional parameters to encode a GainMap compressed with a mimeType

## Type Declaration

### withWorker?

> `optional` **withWorker?**: [`WorkerInterfaceImplementation`](../wiki/worker-interface.TypeAlias.WorkerInterfaceImplementation)

Encodes the Gainmap using a Web Worker
