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

[src/worker/worker-types.ts:33](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/worker/worker-types.ts#L33)

___

### Transferable

Ƭ **Transferable**: `ArrayBufferLike` \| `ImageBitmap`

Transferable

#### Defined in

[src/worker/worker-types.ts:23](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/worker/worker-types.ts#L23)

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

[src/worker/worker-types.ts:31](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/worker/worker-types.ts#L31)

___

### WorkerInterface

Ƭ **WorkerInterface**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `compress` | { `request`: { `payload`: [`CompressParameters`](../wiki/index#compressparameters) ; `type`: ``"compress"``  } ; `result`: `Awaited`<[`CompressedImage`](../wiki/index#compressedimage)\> & { `source`: `Uint8ClampedArray`  }  } |
| `compress.request` | { `payload`: [`CompressParameters`](../wiki/index#compressparameters) ; `type`: ``"compress"``  } |
| `compress.request.payload` | [`CompressParameters`](../wiki/index#compressparameters) |
| `compress.request.type` | ``"compress"`` |
| `compress.result` | `Awaited`<[`CompressedImage`](../wiki/index#compressedimage)\> & { `source`: `Uint8ClampedArray`  } |
| `encodeGainmapBuffers` | { `request`: { `payload`: [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters) ; `type`: ``"encode-gainmap-buffers"``  } ; `result`: [`EncodeBuffersResult`](../wiki/index#encodebuffersresult) & { `hdr`: [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters)[``"hdr"``] ; `sdr`: [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters)[``"sdr"``]  }  } |
| `encodeGainmapBuffers.request` | { `payload`: [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters) ; `type`: ``"encode-gainmap-buffers"``  } |
| `encodeGainmapBuffers.request.payload` | [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters) |
| `encodeGainmapBuffers.request.type` | ``"encode-gainmap-buffers"`` |
| `encodeGainmapBuffers.result` | [`EncodeBuffersResult`](../wiki/index#encodebuffersresult) & { `hdr`: [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters)[``"hdr"``] ; `sdr`: [`EncodeBuffersParameters`](../wiki/index#encodebuffersparameters)[``"sdr"``]  } |

#### Defined in

[src/worker/worker-types.ts:3](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/worker/worker-types.ts#L3)

___

### WorkerInterfaceImplementation

Ƭ **WorkerInterfaceImplementation**: { [k in keyof WorkerInterface]: Function }

#### Defined in

[src/worker/worker-types.ts:25](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/worker/worker-types.ts#L25)

___

### WorkerRequest

Ƭ **WorkerRequest**: [`WorkerInterface`](../wiki/worker.worker-interface#workerinterface)[keyof [`WorkerInterface`](../wiki/worker.worker-interface#workerinterface)][``"request"``]

#### Defined in

[src/worker/worker-types.ts:29](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/worker/worker-types.ts#L29)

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

[src/worker/worker-interface.ts:12](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/worker/worker-interface.ts#L12)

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

[src/worker/worker-interface.ts:20](https://github.com/MONOGRID/gainmap-js/blob/2011a39/src/worker/worker-interface.ts#L20)
