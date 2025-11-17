[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterface

# Type Alias: WorkerInterface

> **WorkerInterface** = `object`

Defined in: [src/worker-types.ts:3](https://github.com/MONOGRID/gainmap-js/blob/244748216866a40c1e424bfff9084eb169523296/src/worker-types.ts#L3)

## Properties

### compress

> **compress**: `object`

Defined in: [src/worker-types.ts:4](https://github.com/MONOGRID/gainmap-js/blob/244748216866a40c1e424bfff9084eb169523296/src/worker-types.ts#L4)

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
