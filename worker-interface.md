# Module: worker-interface

## Table of contents

### Type Aliases

- [PromiseWorkerType](../wiki/worker-interface#promiseworkertype)
- [Transferable](../wiki/worker-interface#transferable)
- [WithTransferListFunction](../wiki/worker-interface#withtransferlistfunction)
- [WorkerInterface](../wiki/worker-interface#workerinterface)
- [WorkerInterfaceImplementation](../wiki/worker-interface#workerinterfaceimplementation)
- [WorkerRequest](../wiki/worker-interface#workerrequest)

### Functions

- [getPromiseWorker](../wiki/worker-interface#getpromiseworker)
- [getWorkerInterface](../wiki/worker-interface#getworkerinterface)

## Type Aliases

### PromiseWorkerType

Ƭ **PromiseWorkerType**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `postMessage` | (`message`: `any`, `transferables?`: [`Transferable`](../wiki/worker-interface#transferable)[]) => `Promise`\<`any`\> |

#### Defined in

[src/worker-types.ts:26](https://github.com/MONOGRID/gainmap-js/blob/24e3887/src/worker-types.ts#L26)

___

### Transferable

Ƭ **Transferable**: `ArrayBufferLike` \| `ImageBitmap`

Transferable

#### Defined in

[src/worker-types.ts:16](https://github.com/MONOGRID/gainmap-js/blob/24e3887/src/worker-types.ts#L16)

___

### WithTransferListFunction

Ƭ **WithTransferListFunction**: \<T\>(`payload`: `T`, `transferList`: [`Transferable`](../wiki/worker-interface#transferable)[]) => `T`

#### Type declaration

▸ \<`T`\>(`payload`, `transferList`): `T`

##### Type parameters

| Name |
| :------ |
| `T` |

##### Parameters

| Name | Type |
| :------ | :------ |
| `payload` | `T` |
| `transferList` | [`Transferable`](../wiki/worker-interface#transferable)[] |

##### Returns

`T`

#### Defined in

[src/worker-types.ts:24](https://github.com/MONOGRID/gainmap-js/blob/24e3887/src/worker-types.ts#L24)

___

### WorkerInterface

Ƭ **WorkerInterface**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `compress` | \{ `request`: \{ `payload`: [`CompressParameters`](../wiki/encode#compressparameters) ; `type`: ``"compress"``  } ; `result`: `Awaited`\<[`CompressedImage`](../wiki/encode#compressedimage)\> & \{ `source`: `Uint8ClampedArray`  }  } |
| `compress.request` | \{ `payload`: [`CompressParameters`](../wiki/encode#compressparameters) ; `type`: ``"compress"``  } |
| `compress.request.payload` | [`CompressParameters`](../wiki/encode#compressparameters) |
| `compress.request.type` | ``"compress"`` |
| `compress.result` | `Awaited`\<[`CompressedImage`](../wiki/encode#compressedimage)\> & \{ `source`: `Uint8ClampedArray`  } |

#### Defined in

[src/worker-types.ts:3](https://github.com/MONOGRID/gainmap-js/blob/24e3887/src/worker-types.ts#L3)

___

### WorkerInterfaceImplementation

Ƭ **WorkerInterfaceImplementation**: \{ [k in keyof WorkerInterface]: Function }

#### Defined in

[src/worker-types.ts:18](https://github.com/MONOGRID/gainmap-js/blob/24e3887/src/worker-types.ts#L18)

___

### WorkerRequest

Ƭ **WorkerRequest**: [`WorkerInterface`](../wiki/worker-interface#workerinterface)[keyof [`WorkerInterface`](../wiki/worker-interface#workerinterface)][``"request"``]

#### Defined in

[src/worker-types.ts:22](https://github.com/MONOGRID/gainmap-js/blob/24e3887/src/worker-types.ts#L22)

## Functions

### getPromiseWorker

▸ **getPromiseWorker**(`worker`): [`PromiseWorkerType`](../wiki/worker-interface#promiseworkertype)

Wraps a Regular worker into a `PromiseWorker`

#### Parameters

| Name | Type |
| :------ | :------ |
| `worker` | `Worker` |

#### Returns

[`PromiseWorkerType`](../wiki/worker-interface#promiseworkertype)

#### Defined in

[src/worker-interface.ts:13](https://github.com/MONOGRID/gainmap-js/blob/24e3887/src/worker-interface.ts#L13)

___

### getWorkerInterface

▸ **getWorkerInterface**(`worker`): [`WorkerInterfaceImplementation`](../wiki/worker-interface#workerinterfaceimplementation)

Returns an interface where methods of the worker can be called by the host site

#### Parameters

| Name | Type |
| :------ | :------ |
| `worker` | [`PromiseWorkerType`](../wiki/worker-interface#promiseworkertype) |

#### Returns

[`WorkerInterfaceImplementation`](../wiki/worker-interface#workerinterfaceimplementation)

**`Example`**

```ts
// this assumes a vite-like bundler understands the `?worker` import
import GainMapWorker from '@monogrid/gainmap-js/worker?worker'
import { getPromiseWorker, getWorkerInterface } from '@monogrid/gainmap-js/worker-interface'

// turn our Worker into a PromiseWorker
const promiseWorker = getPromiseWorker(new GainMapWorker())
// get the interface
const workerInterface = getWorkerInterface(promiseWorker)
```

#### Defined in

[src/worker-interface.ts:33](https://github.com/MONOGRID/gainmap-js/blob/24e3887/src/worker-interface.ts#L33)
