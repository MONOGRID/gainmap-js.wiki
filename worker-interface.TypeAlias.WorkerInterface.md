[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterface

# Type Alias: WorkerInterface

> **WorkerInterface** = `object`

Defined in: [src/worker-types.ts:3](https://github.com/MONOGRID/gainmap-js/blob/0d85becd0e8b79fc5adfb5bbd757e35e032ee77e/src/worker-types.ts#L3)

## Properties

### compress

> **compress**: `object`

Defined in: [src/worker-types.ts:4](https://github.com/MONOGRID/gainmap-js/blob/0d85becd0e8b79fc5adfb5bbd757e35e032ee77e/src/worker-types.ts#L4)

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
