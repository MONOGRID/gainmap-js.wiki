[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterfaceImplementation

# Type Alias: WorkerInterfaceImplementation

> **WorkerInterfaceImplementation** = `{ [k in keyof WorkerInterface]: (payload: WorkerInterface[k]["request"]["payload"]) => Promise<WorkerInterface[k]["result"]> }`

Defined in: [src/worker-types.ts:18](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/worker-types.ts#L18)
