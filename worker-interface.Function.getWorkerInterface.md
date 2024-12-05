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

[src/worker-interface.ts:33](https://github.com/MONOGRID/gainmap-js/blob/93bf1c26b8332025ac57043c210d95e37c4dd83e/src/worker-interface.ts#L33)
