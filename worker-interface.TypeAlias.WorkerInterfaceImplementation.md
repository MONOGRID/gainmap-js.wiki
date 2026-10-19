[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterfaceImplementation

# Type Alias: WorkerInterfaceImplementation

> **WorkerInterfaceImplementation** = `{ [k in keyof WorkerInterface]: (payload: WorkerInterface[k]["request"]["payload"]) => Promise<WorkerInterface[k]["result"]> }`

Defined in: [src/worker-types.ts:18](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/worker-types.ts#L18)
