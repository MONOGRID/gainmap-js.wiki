[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterface

# Type Alias: WorkerInterface

> **WorkerInterface**: `object`

## Type declaration

### compress

> **compress**: `object`

### compress.request

> **request**: `object`

### compress.request.payload

> **payload**: [`CompressParameters`](../wiki/encode.TypeAlias.CompressParameters)

### compress.request.type

> **type**: `"compress"`

### compress.result

> **result**: `Awaited`\<[`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)\> & `object`

#### Type declaration

##### source

> **source**: `Uint8ClampedArray`

## Defined in

[src/worker-types.ts:3](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/worker-types.ts#L3)
