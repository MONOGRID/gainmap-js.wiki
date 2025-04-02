[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / GainMapEncoderMaterial

# Class: GainMapEncoderMaterial

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:46](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L46)

A Material which is able to encode a gainmap

## Extends

- `ShaderMaterial`

## Constructors

### Constructor

> **new GainMapEncoderMaterial**(`params`): `GainMapEncoderMaterial`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:56](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L56)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:151](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L151)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:146](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L146)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:98](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L98)

##### See

[GainmapEncodingParameters.gamma](../wiki/encode.TypeAlias.GainmapEncodingParameters#gamma)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gamma**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:99](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L99)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### hdrCapacityMax

#### Get Signature

> **get** **hdrCapacityMax**(): `number`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:162](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L162)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:157](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L157)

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

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:136](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L136)

##### See

[GainmapEncodingParameters.maxContentBoost](../wiki/encode.TypeAlias.GainmapEncodingParameters#maxcontentboost)

##### Remarks

Non logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **maxContentBoost**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:137](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L137)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### minContentBoost

#### Get Signature

> **get** **minContentBoost**(): `number`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:126](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L126)

##### See

[GainmapEncodingParameters.minContentBoost](../wiki/encode.TypeAlias.GainmapEncodingParameters#mincontentboost)

##### Remarks

Non logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **minContentBoost**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:127](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L127)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### offsetHdr

#### Get Signature

> **get** **offsetHdr**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:107](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L107)

##### See

[GainmapEncodingParameters.offsetHdr](../wiki/encode.TypeAlias.GainmapEncodingParameters#offsethdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetHdr**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:108](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L108)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### offsetSdr

#### Get Signature

> **get** **offsetSdr**(): \[`number`, `number`, `number`\]

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:116](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L116)

##### See

[GainmapEncodingParameters.offsetSdr](../wiki/encode.TypeAlias.GainmapEncodingParameters#offsetsdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetSdr**(`value`): `void`

Defined in: [src/encode/materials/GainMapEncoderMaterial.ts:117](https://github.com/MONOGRID/gainmap-js/blob/501e7811b45689090569ce87498b6885f458b7cc/src/encode/materials/GainMapEncoderMaterial.ts#L117)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`
