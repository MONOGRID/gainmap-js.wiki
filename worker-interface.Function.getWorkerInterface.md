[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / getWorkerInterface

# Function: getWorkerInterface()

> **getWorkerInterface**(`worker`): [`WorkerInterfaceImplementation`](../wiki/worker-interface.TypeAlias.WorkerInterfaceImplementation)

Returns an interface where methods of the worker can be called by the host site

## Parameters

• **worker**: [`PromiseWorkerType`](../wiki/worker-interface.TypeAlias.PromiseWorkerType)

## Returns

[`WorkerInterfaceImplementation`](../wiki/worker-interface.TypeAlias.WorkerInterfaceImplementation)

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

## Defined in

[src/worker-interface.ts:33](https://github.com/MONOGRID/gainmap-js/blob/b6a607d1be3e7e86524e059c9eb61c8ee2a9e6f7/src/worker-interface.ts#L33)
