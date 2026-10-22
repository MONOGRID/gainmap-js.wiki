[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / EncodingParametersWithCompression

# Type Alias: EncodingParametersWithCompression

> **EncodingParametersWithCompression** = [`EncodingParametersBase`](../wiki/encode.TypeAlias.EncodingParametersBase) & [`CompressOptions`](../wiki/encode.TypeAlias.CompressOptions) & `object`

Defined in: [src/encode/types.ts:179](https://github.com/MONOGRID/gainmap-js/blob/892af77a3693512b39f733a66dd12ddd08779f42/src/encode/types.ts#L179)

Additional parameters to encode a GainMap compressed with a mimeType

## Type Declaration

### withWorker?

> `optional` **withWorker?**: [`WorkerInterfaceImplementation`](../wiki/worker-interface.TypeAlias.WorkerInterfaceImplementation)

Encodes the Gainmap using a Web Worker
