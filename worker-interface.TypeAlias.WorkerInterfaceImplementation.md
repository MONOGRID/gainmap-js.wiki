[@monogrid/gainmap-js](../wiki/modules) / [worker-interface](../wiki/worker-interface) / WorkerInterfaceImplementation

# Type Alias: WorkerInterfaceImplementation

> **WorkerInterfaceImplementation** = `{ [k in keyof WorkerInterface]: (payload: WorkerInterface[k]["request"]["payload"]) => Promise<WorkerInterface[k]["result"]> }`

Defined in: [src/worker-types.ts:18](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/worker-types.ts#L18)
