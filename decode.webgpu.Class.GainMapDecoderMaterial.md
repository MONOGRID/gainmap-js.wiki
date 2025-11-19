[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / GainMapDecoderMaterial

# Class: GainMapDecoderMaterial

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:18](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L18)

A Material which is able to decode the Gainmap into a full HDR Representation using TSL (Three.js Shading Language)

## Extends

- `MeshBasicNodeMaterial`

## Constructors

### Constructor

> **new GainMapDecoderMaterial**(`params`): `GainMapDecoderMaterial`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:37](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L37)

#### Parameters

##### params

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & `object`

#### Returns

`GainMapDecoderMaterial`

#### Overrides

`MeshBasicNodeMaterial.constructor`

## Accessors

### gainMap

#### Get Signature

> **get** **gainMap**(): `Texture`\<`unknown`\>

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:99](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L99)

##### Returns

`Texture`\<`unknown`\>

#### Set Signature

> **set** **gainMap**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:100](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L100)

##### Parameters

###### value

`Texture`

##### Returns

`void`

***

### gainMapMax

#### Get Signature

> **get** **gainMapMax**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:144](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L144)

##### See

[GainMapMetadata.gainMapMax](../wiki/core.TypeAlias.GainMapMetadata#gainmapmax)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMax**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:148](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L148)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### gainMapMin

#### Get Signature

> **get** **gainMapMin**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:131](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L131)

##### See

[GainMapMetadata.gainMapMin](../wiki/core.TypeAlias.GainMapMetadata#gainmapmin)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMin**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:135](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L135)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### gamma

#### Get Signature

> **get** **gamma**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:157](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L157)

##### See

[GainMapMetadata.gamma](../wiki/core.TypeAlias.GainMapMetadata#gamma)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gamma**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:161](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L161)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### hdrCapacityMax

#### Get Signature

> **get** **hdrCapacityMax**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:181](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L181)

##### See

[GainMapMetadata.hdrCapacityMax](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymax)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMax**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:182](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L182)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### hdrCapacityMin

#### Get Signature

> **get** **hdrCapacityMin**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:171](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L171)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMin**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:172](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L172)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### maxDisplayBoost

#### Get Signature

> **get** **maxDisplayBoost**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:191](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L191)

##### See

[GainmapDecodingParameters.maxDisplayBoost](../wiki/decode.TypeAlias.GainmapDecodingParameters#maxdisplayboost)

##### Remarks

Non Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **maxDisplayBoost**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:192](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L192)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### offsetHdr

#### Get Signature

> **get** **offsetHdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:105](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L105)

##### See

[GainMapMetadata.offsetHdr](../wiki/core.TypeAlias.GainMapMetadata#offsethdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetHdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:109](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L109)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### offsetSdr

#### Get Signature

> **get** **offsetSdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:118](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L118)

##### See

[GainMapMetadata.offsetSdr](../wiki/core.TypeAlias.GainMapMetadata#offsetsdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetSdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:122](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L122)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### sdr

#### Get Signature

> **get** **sdr**(): `Texture`\<`unknown`\>

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:96](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L96)

##### Returns

`Texture`\<`unknown`\>

#### Set Signature

> **set** **sdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:97](https://github.com/MONOGRID/gainmap-js/blob/3e6c762c21307934797129bb6f89570cbe57a2a1/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L97)

##### Parameters

###### value

`Texture`

##### Returns

`void`
