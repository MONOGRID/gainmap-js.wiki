# Module: worker/worker-interface

## Table of contents

### Type Aliases

- [PromiseWorkerType](../wiki/worker.worker-interface#promiseworkertype)
- [Transferable](../wiki/worker.worker-interface#transferable)
- [WithTranferListFunction](../wiki/worker.worker-interface#withtranferlistfunction)
- [WorkerInterface](../wiki/worker.worker-interface#workerinterface)
- [WorkerInterfaceImplementation](../wiki/worker.worker-interface#workerinterfaceimplementation)
- [WorkerRequest](../wiki/worker.worker-interface#workerrequest)

### Functions

- [getPromiseWorker](../wiki/worker.worker-interface#getpromiseworker)
- [getWorkerInterface](../wiki/worker.worker-interface#getworkerinterface)

## Type Aliases

### PromiseWorkerType

Ƭ **PromiseWorkerType**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `postMessage` | (`message`: `any`, `transferables?`: [`Transferable`](../wiki/worker.worker-interface#transferable)[]) => `Promise`<`any`\> |

#### Defined in

[src/worker/worker-types.ts:27](https://github.com/MONOGRID/gainmap-js/blob/a30708f/src/worker/worker-types.ts#L27)

___

### Transferable

Ƭ **Transferable**: `ArrayBufferLike` \| `ImageBitmap`

Transferable

#### Defined in

[src/worker/worker-types.ts:17](https://github.com/MONOGRID/gainmap-js/blob/a30708f/src/worker/worker-types.ts#L17)

___

### WithTranferListFunction

Ƭ **WithTranferListFunction**: <T\>(`payload`: `T`, `transferList`: [`Transferable`](../wiki/worker.worker-interface#transferable)[]) => `T`

#### Type declaration

▸ <`T`\>(`payload`, `transferList`): `T`

##### Type parameters

| Name |
| :------ |
| `T` |

##### Parameters

| Name | Type |
| :------ | :------ |
| `payload` | `T` |
| `transferList` | [`Transferable`](../wiki/worker.worker-interface#transferable)[] |

##### Returns

`T`

#### Defined in

[src/worker/worker-types.ts:25](https://github.com/MONOGRID/gainmap-js/blob/a30708f/src/worker/worker-types.ts#L25)

___

### WorkerInterface

Ƭ **WorkerInterface**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `encodeGainmapBuffers` | { `request`: { `payload`: [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters) ; `type`: ``"encode-gainmap-buffers"``  } ; `result`: `ReturnType`<typeof [`encodeBuffers`](../wiki/index#encodebuffers)\> & { `hdr`: `Uint8Array` \| `Uint8ClampedArray` \| `Float32Array` \| `Uint16Array` ; `sdr`: `Uint8ClampedArray`  }  } |
| `encodeGainmapBuffers.request` | { `payload`: [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters) ; `type`: ``"encode-gainmap-buffers"``  } |
| `encodeGainmapBuffers.request.payload` | [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters) |
| `encodeGainmapBuffers.request.type` | ``"encode-gainmap-buffers"`` |
| `encodeGainmapBuffers.result` | `ReturnType`<typeof [`encodeBuffers`](../wiki/index#encodebuffers)\> & { `hdr`: `Uint8Array` \| `Uint8ClampedArray` \| `Float32Array` \| `Uint16Array` ; `sdr`: `Uint8ClampedArray`  } |

#### Defined in

[src/worker/worker-types.ts:4](https://github.com/MONOGRID/gainmap-js/blob/a30708f/src/worker/worker-types.ts#L4)

___

### WorkerInterfaceImplementation

Ƭ **WorkerInterfaceImplementation**: { [k in keyof WorkerInterface]: Function }

#### Defined in

[src/worker/worker-types.ts:19](https://github.com/MONOGRID/gainmap-js/blob/a30708f/src/worker/worker-types.ts#L19)

___

### WorkerRequest

Ƭ **WorkerRequest**: [`WorkerInterface`](../wiki/worker.worker-interface#workerinterface)[keyof [`WorkerInterface`](../wiki/worker.worker-interface#workerinterface)][``"request"``]

#### Defined in

[src/worker/worker-types.ts:23](https://github.com/MONOGRID/gainmap-js/blob/a30708f/src/worker/worker-types.ts#L23)

## Functions

### getPromiseWorker

▸ **getPromiseWorker**(`worker`): [`PromiseWorkerType`](../wiki/worker.worker-interface#promiseworkertype)

#### Parameters

| Name | Type |
| :------ | :------ |
| `worker` | `Worker` |

#### Returns

[`PromiseWorkerType`](../wiki/worker.worker-interface#promiseworkertype)

#### Defined in

[src/worker/worker-interface.ts:12](https://github.com/MONOGRID/gainmap-js/blob/a30708f/src/worker/worker-interface.ts#L12)

___

### getWorkerInterface

▸ **getWorkerInterface**(`worker`): [`WorkerInterfaceImplementation`](../wiki/worker.worker-interface#workerinterfaceimplementation)

#### Parameters

| Name | Type |
| :------ | :------ |
| `worker` | [`PromiseWorkerType`](../wiki/worker.worker-interface#promiseworkertype) |

#### Returns

[`WorkerInterfaceImplementation`](../wiki/worker.worker-interface#workerinterfaceimplementation)

#### Defined in

[src/worker/worker-interface.ts:20](https://github.com/MONOGRID/gainmap-js/blob/a30708f/src/worker/worker-interface.ts#L20)
