[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / GainMapEncoderMaterial

# Class: GainMapEncoderMaterial

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:56](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L56)

A Material which is able to encode a gainmap

## Extends

- `ShaderMaterial`

## Constructors

### Constructor

> **new GainMapEncoderMaterial**(`params`): `GainMapEncoderMaterial`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:66](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L66)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:167](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L167)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:162](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L162)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:110](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L110)

##### See

[GainmapEncodingParameters.gamma](../wiki/encode.TypeAlias.GainmapEncodingParameters#gamma)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gamma**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:111](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L111)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### hdrCapacityMax

#### Get Signature

> **get** **hdrCapacityMax**(): `number`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:178](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L178)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:173](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L173)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:149](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L149)

##### See

[GainmapEncodingParameters.maxContentBoost](../wiki/encode.TypeAlias.GainmapEncodingParameters#maxcontentboost)

##### Remarks

Non logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **maxContentBoost**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:150](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L150)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### minContentBoost

#### Get Signature

> **get** **minContentBoost**(): `number`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:138](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L138)

##### See

[GainmapEncodingParameters.minContentBoost](../wiki/encode.TypeAlias.GainmapEncodingParameters#mincontentboost)

##### Remarks

Non logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **minContentBoost**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:139](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L139)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### offsetHdr

#### Get Signature

> **get** **offsetHdr**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:119](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L119)

##### See

[GainmapEncodingParameters.offsetHdr](../wiki/encode.TypeAlias.GainmapEncodingParameters#offsethdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetHdr**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:120](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L120)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### offsetSdr

#### Get Signature

> **get** **offsetSdr**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:128](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L128)

##### See

[GainmapEncodingParameters.offsetSdr](../wiki/encode.TypeAlias.GainmapEncodingParameters#offsetsdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetSdr**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:129](https://github.com/MONOGRID/gainmap-js/blob/3f0a827bf238a0e6aab276236d11f113aeee438f/src/encode/materials/GainMapEncoderMaterial.ts#L129)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`
