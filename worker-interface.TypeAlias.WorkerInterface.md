[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterface

# Type Alias: WorkerInterface

> **WorkerInterface** = `object`

Defined in: [src/worker-types.ts:3](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/worker-types.ts#L3)

## Properties

### compress

> **compress**: `object`

Defined in: [src/worker-types.ts:4](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/worker-types.ts#L4)

#### request

> **request**: `object`

##### request.payload

> **payload**: [`CompressParameters`](../wiki/encode.TypeAlias.CompressParameters)

##### request.type

> **type**: `"compress"`

#### result

> **result**: `Awaited`\<[`CompressedImage`](../wiki/encode.TypeAlias.CompressedImage)\> & `object`

##### Type declaration

###### source

> **source**: `Uint8ClampedArray`
