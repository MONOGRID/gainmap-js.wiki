[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / GainMapDecoderMaterial

# Class: GainMapDecoderMaterial

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:18](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L18)

A Material which is able to decode the Gainmap into a full HDR Representation using TSL (Three.js Shading Language)

## Extends

- `MeshBasicNodeMaterial`

## Constructors

### Constructor

> **new GainMapDecoderMaterial**(`params`): `GainMapDecoderMaterial`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:37](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L37)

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

> **get** **gainMap**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:86](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L86)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

#### Set Signature

> **set** **gainMap**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:87](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L87)

##### Parameters

###### value

`Texture`

##### Returns

`void`

***

### gainMapMax

#### Get Signature

> **get** **gainMapMax**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:131](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L131)

##### See

[GainMapMetadata.gainMapMax](../wiki/core.TypeAlias.GainMapMetadata#gainmapmax)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMax**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:135](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L135)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### gainMapMin

#### Get Signature

> **get** **gainMapMin**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:118](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L118)

##### See

[GainMapMetadata.gainMapMin](../wiki/core.TypeAlias.GainMapMetadata#gainmapmin)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMin**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:122](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L122)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### gamma

#### Get Signature

> **get** **gamma**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:144](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L144)

##### See

[GainMapMetadata.gamma](../wiki/core.TypeAlias.GainMapMetadata#gamma)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gamma**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:148](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L148)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### hdrCapacityMax

#### Get Signature

> **get** **hdrCapacityMax**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:168](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L168)

##### See

[GainMapMetadata.hdrCapacityMax](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymax)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMax**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:169](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L169)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### hdrCapacityMin

#### Get Signature

> **get** **hdrCapacityMin**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:158](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L158)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMin**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:159](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L159)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### maxDisplayBoost

#### Get Signature

> **get** **maxDisplayBoost**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:178](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L178)

##### See

[GainmapDecodingParameters.maxDisplayBoost](../wiki/decode.TypeAlias.GainmapDecodingParameters#maxdisplayboost)

##### Remarks

Non Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **maxDisplayBoost**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:179](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L179)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### offsetHdr

#### Get Signature

> **get** **offsetHdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:92](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L92)

##### See

[GainMapMetadata.offsetHdr](../wiki/core.TypeAlias.GainMapMetadata#offsethdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetHdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:96](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L96)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### offsetSdr

#### Get Signature

> **get** **offsetSdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:105](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L105)

##### See

[GainMapMetadata.offsetSdr](../wiki/core.TypeAlias.GainMapMetadata#offsetsdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetSdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:109](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L109)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### sdr

#### Get Signature

> **get** **sdr**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:83](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L83)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

#### Set Signature

> **set** **sdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:84](https://github.com/MONOGRID/gainmap-js/blob/21fbf023dbc17188c690b6191304ebef6499c8ae/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L84)

##### Parameters

###### value

`Texture`

##### Returns

`void`
