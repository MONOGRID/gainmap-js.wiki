[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterface

# Type Alias: WorkerInterface

> **WorkerInterface** = `object`

Defined in: [src/worker-types.ts:3](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/worker-types.ts#L3)

## Properties

### compress

> **compress**: `object`

Defined in: [src/worker-types.ts:4](https://github.com/MONOGRID/gainmap-js/blob/b87b2b0bb2f98e49d200e4c5ebaf8a9b6c67f653/src/worker-types.ts#L4)

#### request

> **request**: `object`

##### request.payload

> **payload**: [`CompressParameters`](../wiki/encode.TypeAlias.CompressParameters)

##### request.type

> **type**: `"compress"`

#### result

> **result**: `Awaited`\<[`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)\> & `object`

##### Type Declaration

###### source

> **source**: `Uint8ClampedArray`
