[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / getWorkerInterface

# Function: getWorkerInterface()

> **getWorkerInterface**(`worker`): [`WorkerInterfaceImplementation`](../wiki/worker-interface.Type.WorkerInterfaceImplementation)

Returns an interface where methods of the worker can be called by the host site

## Parameters

• **worker**: [`PromiseWorkerType`](../wiki/worker-interface.Type.PromiseWorkerType)

## Returns

[`WorkerInterfaceImplementation`](../wiki/worker-interface.Type.WorkerInterfaceImplementation)

## Example

```ts
// this assumes a vite-like bundler understands the `?worker` import
import GainMapWorker from '@monogrid/gainmap-js/worker?worker'
import { getPromiseWorker, getWorkerInterface } from '@monogrid/gainmap-js/worker-interface'

// turn our Worker into a PromiseWorker
const promiseWorker = getPromiseWorker(new GainMapWorker())
// get the interface
const workerInterface = getWorkerInterface(promiseWorker)
```

## Source

[src/worker-interface.ts:33](https://github.com/MONOGRID/gainmap-js/blob/c82cc167d369b1fc7ec6cf4e30a7e110cf41ce6c/src/worker-interface.ts#L33)
