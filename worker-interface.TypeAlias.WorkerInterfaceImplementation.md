[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterfaceImplementation

# Type Alias: WorkerInterfaceImplementation

> **WorkerInterfaceImplementation** = `{ [k in keyof WorkerInterface]: (payload: WorkerInterface[k]["request"]["payload"]) => Promise<WorkerInterface[k]["result"]> }`

Defined in: [src/worker-types.ts:18](https://github.com/MONOGRID/gainmap-js/blob/2ba3a09162a0e154d26d535af7a986d06194a449/src/worker-types.ts#L18)
