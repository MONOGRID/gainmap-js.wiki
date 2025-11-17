[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / EncodingParametersWithCompression

# Type Alias: EncodingParametersWithCompression

> **EncodingParametersWithCompression** = [`EncodingParametersBase`](../wiki/encode.TypeAlias.EncodingParametersBase) & [`CompressOptions`](../wiki/encode.TypeAlias.CompressOptions) & `object`

Defined in: [src/encode/types.ts:181](https://github.com/MONOGRID/gainmap-js/blob/244748216866a40c1e424bfff9084eb169523296/src/encode/types.ts#L181)

Additional parameters to encode a GainMap compressed with a mimeType

## Type Declaration

### withWorker?

> `optional` **withWorker**: [`WorkerInterfaceImplementation`](../wiki/worker-interface.TypeAlias.WorkerInterfaceImplementation)

Encodes the Gainmap using a Web Worker
