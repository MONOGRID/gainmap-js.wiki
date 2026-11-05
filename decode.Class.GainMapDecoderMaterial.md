[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainMapDecoderMaterial

# Class: GainMapDecoderMaterial

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:48](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L48)

A Material which is able to decode the Gainmap into a full HDR Representation

## Extends

- `ShaderMaterial`

## Constructors

### Constructor

> **new GainMapDecoderMaterial**(`params`): `GainMapDecoderMaterial`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:56](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L56)

#### Parameters

##### params

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & `object`

#### Returns

`GainMapDecoderMaterial`

#### Overrides

`ShaderMaterial.constructor`

## Accessors

### gainMap

#### Get Signature

> **get** **gainMap**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:89](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L89)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

#### Set Signature

> **set** **gainMap**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:90](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L90)

##### Parameters

###### value

`Texture`

##### Returns

`void`

***

### gainMapMax

#### Get Signature

> **get** **gainMapMax**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:109](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L109)

##### See

[GainMapMetadata.gainMapMax](../wiki/core.TypeAlias.GainMapMetadata#gainmapmax)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMax**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:110](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L110)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### gainMapMin

#### Get Signature

> **get** **gainMapMin**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:104](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L104)

##### See

[GainMapMetadata.gainMapMin](../wiki/core.TypeAlias.GainMapMetadata#gainmapmin)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMin**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:105](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L105)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### gamma

#### Get Signature

> **get** **gamma**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:115](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L115)

##### See

[GainMapMetadata.gamma](../wiki/core.TypeAlias.GainMapMetadata#gamma)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gamma**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:120](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L120)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### hdrCapacityMax

#### Get Signature

> **get** **hdrCapacityMax**(): `number`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:141](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L141)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMax**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:142](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L142)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### hdrCapacityMin

#### Get Signature

> **get** **hdrCapacityMin**(): `number`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:131](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L131)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMin**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:132](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L132)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### maxDisplayBoost

#### Get Signature

> **get** **maxDisplayBoost**(): `number`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:151](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L151)

##### See

[GainmapDecodingParameters.maxDisplayBoost](../wiki/decode.TypeAlias.GainmapDecodingParameters#maxdisplayboost)

##### Remarks

Non Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **maxDisplayBoost**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:152](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L152)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### offsetHdr

#### Get Signature

> **get** **offsetHdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:94](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L94)

##### See

[GainMapMetadata.offsetHdr](../wiki/core.TypeAlias.GainMapMetadata#offsethdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetHdr**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:95](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L95)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### offsetSdr

#### Get Signature

> **get** **offsetSdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:99](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L99)

##### See

[GainMapMetadata.offsetSdr](../wiki/core.TypeAlias.GainMapMetadata#offsetsdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetSdr**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:100](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L100)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### sdr

#### Get Signature

> **get** **sdr**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:86](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L86)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

#### Set Signature

> **set** **sdr**(`value`): `void`

Defined in: [src/decode/webgl/materials/GainMapDecoderMaterial.ts:87](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgl/materials/GainMapDecoderMaterial.ts#L87)

##### Parameters

###### value

`Texture`

##### Returns

`void`
