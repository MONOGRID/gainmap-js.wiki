[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterfaceImplementation

# Type Alias: WorkerInterfaceImplementation

> **WorkerInterfaceImplementation** = `{ [k in keyof WorkerInterface]: (payload: WorkerInterface[k]["request"]["payload"]) => Promise<WorkerInterface[k]["result"]> }`

Defined in: [src/worker-types.ts:18](https://github.com/MONOGRID/gainmap-js/blob/efe9079becfba3be19b0ffecfc0e12627277bbbc/src/worker-types.ts#L18)
