[@monogrid/gainmap-js](../wiki/modules) / [core](../wiki/core) / TextureDataTypeToBufferType

# Type Alias: TextureDataTypeToBufferType\<TType\>

> **TextureDataTypeToBufferType**\<`TType`\> = `TType` *extends* *typeof* `UnsignedByteType` ? `Uint8ClampedArray`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `ByteType` ? `Int8Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `ShortType` ? `Int16Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `UnsignedShortType` ? `Uint16Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `IntType` ? `Int32Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `UnsignedIntType` ? `Uint32Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `FloatType` ? `Float32Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `HalfFloatType` ? `Uint16Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `UnsignedShort4444Type` ? `Uint16Array`\<`ArrayBuffer`\> : `TType` *extends* *typeof* `UnsignedShort5551Type` ? `Uint16Array`\<...\> : ... *extends* ... ? ... : ...

Defined in: [src/core/QuadRenderer.ts:44](https://github.com/MONOGRID/gainmap-js/blob/1b8d9297a74bfd8a4c88d0a7cae8733322958056/src/core/QuadRenderer.ts#L44)

Utility Type that translates `three` texture types to their TypedArray counterparts.

## Type Parameters

### TType

`TType` *extends* `TextureDataType`
