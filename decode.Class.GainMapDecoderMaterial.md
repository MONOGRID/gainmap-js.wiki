[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainMapDecoderMaterial

# ~~Class: GainMapDecoderMaterial~~

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:49](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L49)

A Material which is able to decode the Gainmap into a full HDR Representation

## Deprecated

Will be removed in v4.0.0. The decode now happens in `GainMapNode` from `@monogrid/gainmap-js/webgpu`, see the [migration guide](https://github.com/MONOGRID/gainmap-js#migrating-to-v400).

## Extends

- `ShaderMaterial`

## Constructors

### Constructor

> **new GainMapDecoderMaterial**(`params`): `GainMapDecoderMaterial`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:57](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L57)

#### Parameters

##### params

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & `object`

#### Returns

`GainMapDecoderMaterial`

#### Overrides

`ShaderMaterial.constructor`

## Accessors

### ~~gainMap~~

#### Get Signature

> **get** **gainMap**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:90](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L90)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

#### Set Signature

> **set** **gainMap**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:91](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L91)

##### Parameters

###### value

`Texture`

##### Returns

`void`

***

### ~~gainMapMax~~

#### Get Signature

> **get** **gainMapMax**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:110](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L110)

##### See

[GainMapMetadata.gainMapMax](../wiki/core.TypeAlias.GainMapMetadata#gainmapmax)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMax**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:111](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L111)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~gainMapMin~~

#### Get Signature

> **get** **gainMapMin**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:105](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L105)

##### See

[GainMapMetadata.gainMapMin](../wiki/core.TypeAlias.GainMapMetadata#gainmapmin)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMin**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:106](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L106)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~gamma~~

#### Get Signature

> **get** **gamma**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:116](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L116)

##### See

[GainMapMetadata.gamma](../wiki/core.TypeAlias.GainMapMetadata#gamma)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gamma**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:121](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L121)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~hdrCapacityMax~~

#### Get Signature

> **get** **hdrCapacityMax**(): `number`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:142](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L142)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMax**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:143](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L143)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### ~~hdrCapacityMin~~

#### Get Signature

> **get** **hdrCapacityMin**(): `number`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:132](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L132)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMin**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:133](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L133)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### ~~maxDisplayBoost~~

#### Get Signature

> **get** **maxDisplayBoost**(): `number`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:152](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L152)

##### See

[GainmapDecodingParameters.maxDisplayBoost](../wiki/decode.TypeAlias.GainmapDecodingParameters#maxdisplayboost)

##### Remarks

Non Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **maxDisplayBoost**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:153](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L153)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### ~~offsetHdr~~

#### Get Signature

> **get** **offsetHdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:95](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L95)

##### See

[GainMapMetadata.offsetHdr](../wiki/core.TypeAlias.GainMapMetadata#offsethdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetHdr**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:96](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L96)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~offsetSdr~~

#### Get Signature

> **get** **offsetSdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:100](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L100)

##### See

[GainMapMetadata.offsetSdr](../wiki/core.TypeAlias.GainMapMetadata#offsetsdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetSdr**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:101](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L101)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~sdr~~

#### Get Signature

> **get** **sdr**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:87](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L87)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

#### Set Signature

> **set** **sdr**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:88](https://github.com/MONOGRID/gainmap-js/blob/e8996f2e3bf00fed02054b13a0d1d8c8a0474afe/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L88)

##### Parameters

###### value

`Texture`

##### Returns

`void`
