[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / EncodingParametersWithCompression

# Type Alias: EncodingParametersWithCompression

> **EncodingParametersWithCompression** = [`EncodingParametersBase`](../wiki/encode.TypeAlias.EncodingParametersBase) & [`CompressOptions`](../wiki/encode.TypeAlias.CompressOptions) & `object`

Defined in: [src/encode/types.ts:182](https://github.com/MONOGRID/gainmap-js/blob/8c163da5c208412814d3f4ee9e3647d0ad3bba12/src/encode/types.ts#L182)

Additional parameters to encode a GainMap compressed with a mimeType

## Type Declaration

### withWorker?

> `optional` **withWorker**: [`WorkerInterfaceImplementation`](../wiki/worker-interface.TypeAlias.WorkerInterfaceImplementation)

Encodes the Gainmap using a Web Worker
