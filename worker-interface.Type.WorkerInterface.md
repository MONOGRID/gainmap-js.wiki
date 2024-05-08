[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterface

# Type alias: WorkerInterface

> **WorkerInterface**: `object`

## Type declaration

### compress

> **compress**: `object`

### compress.request

> **request**: `object`

### compress.request.payload

> **payload**: [`CompressParameters`](../wiki/encode.Type.CompressParameters)

### compress.request.type

> **type**: `"compress"`

### compress.result

> **result**: `Awaited`\<[`CompressedImage`](../wiki/encode.Type.CompressedImage)\> & `object`

#### Type declaration

##### source

> **source**: `Uint8ClampedArray`

## Source

[src/worker-types.ts:3](https://github.com/MONOGRID/gainmap-js/blob/c82cc167d369b1fc7ec6cf4e30a7e110cf41ce6c/src/worker-types.ts#L3)
