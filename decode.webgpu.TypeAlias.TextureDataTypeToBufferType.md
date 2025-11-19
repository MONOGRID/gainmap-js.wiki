[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / TextureDataTypeToBufferType

# Type Alias: TextureDataTypeToBufferType\<TType\>

> **TextureDataTypeToBufferType**\<`TType`\> = `TType` *extends* *typeof* `UnsignedByteType` ? `Uint8ClampedArray`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `ByteType` ? `Int8Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `ShortType` ? `Int16Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `UnsignedShortType` ? `Uint16Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `IntType` ? `Int32Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `UnsignedIntType` ? `Uint32Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `FloatType` ? `Float32Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `HalfFloatType` ? `Uint16Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `UnsignedShort4444Type` ? `Uint16Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `UnsignedShort5551Type` ? `Uint16Array`\<...\> : ... *extends* ... ? ... : ...

Defined in: [src/decode/webgpu/core/QuadRenderer.ts:42](https://github.com/MONOGRID/gainmap-js/blob/a0e1c8167e4c1a1c1b4ed4a1519ecf69cd04a916/src/decode/webgpu/core/QuadRenderer.ts#L42)

Utility Type that translates `three` texture types to their TypedArray counterparts.

## Type Parameters

### TType

`TType` *extends* `TextureDataType`
