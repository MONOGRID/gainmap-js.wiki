[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / GainMapEncoderMaterial

# Class: GainMapEncoderMaterial

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:45](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L45)

A Material which is able to encode a gainmap

## Extends

- `ShaderMaterial`

## Constructors

### Constructor

> **new GainMapEncoderMaterial**(`params`): `GainMapEncoderMaterial`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:55](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L55)

#### Parameters

##### params

`object` & [`GainmapEncodingParameters`](../wiki/encode.TypeAlias.GainmapEncodingParameters)

#### Returns

`GainMapEncoderMaterial`

#### Overrides

`ShaderMaterial.constructor`

## Accessors

### gainMapMax

#### Get Signature

> **get** **gainMapMax**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:150](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L150)

##### See

[GainMapMetadata.gainMapMax](../wiki/core.TypeAlias.GainMapMetadata#gainmapmax)

##### Remarks

Logarithmic space

##### Returns

\[`number`, `number`, `number`\]

***

### gainMapMin

#### Get Signature

> **get** **gainMapMin**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:145](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L145)

##### See

[GainMapMetadata.gainMapMin](../wiki/core.TypeAlias.GainMapMetadata#gainmapmin)

##### Remarks

Logarithmic space

##### Returns

\[`number`, `number`, `number`\]

***

### gamma

#### Get Signature

> **get** **gamma**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:97](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L97)

##### See

[GainmapEncodingParameters.gamma](../wiki/encode.TypeAlias.GainmapEncodingParameters#gamma)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gamma**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:98](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L98)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### hdrCapacityMax

#### Get Signature

> **get** **hdrCapacityMax**(): `number`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:161](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L161)

##### See

[GainMapMetadata.hdrCapacityMax](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymax)

##### Remarks

Logarithmic space

##### Returns

`number`

***

### hdrCapacityMin

#### Get Signature

> **get** **hdrCapacityMin**(): `number`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:156](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L156)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Remarks

Logarithmic space

##### Returns

`number`

***

### maxContentBoost

#### Get Signature

> **get** **maxContentBoost**(): `number`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:135](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L135)

##### See

[GainmapEncodingParameters.maxContentBoost](../wiki/encode.TypeAlias.GainmapEncodingParameters#maxcontentboost)

##### Remarks

Non logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **maxContentBoost**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:136](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L136)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### minContentBoost

#### Get Signature

> **get** **minContentBoost**(): `number`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:125](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L125)

##### See

[GainmapEncodingParameters.minContentBoost](../wiki/encode.TypeAlias.GainmapEncodingParameters#mincontentboost)

##### Remarks

Non logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **minContentBoost**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:126](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L126)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### offsetHdr

#### Get Signature

> **get** **offsetHdr**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:106](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L106)

##### See

[GainmapEncodingParameters.offsetHdr](../wiki/encode.TypeAlias.GainmapEncodingParameters#offsethdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetHdr**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:107](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L107)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### offsetSdr

#### Get Signature

> **get** **offsetSdr**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:115](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L115)

##### See

[GainmapEncodingParameters.offsetSdr](../wiki/encode.TypeAlias.GainmapEncodingParameters#offsetsdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetSdr**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:116](https://github.com/MONOGRID/gainmap-js/blob/00b6e43f2ada89e39d76491017ff173574a20873/src/encode/materials/GainMapEncoderMaterial.ts#L116)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`
