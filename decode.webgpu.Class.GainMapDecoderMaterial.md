[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / GainMapDecoderMaterial

# ~~Class: GainMapDecoderMaterial~~

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:19](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L19)

A Material which is able to decode the Gainmap into a full HDR Representation using TSL (Three.js Shading Language)

## Deprecated

Will be removed in v4.0.0. The decode now happens in [GainMapNode](../wiki/decode.webgpu.Class.GainMapNode), see the [migration guide](https://github.com/MONOGRID/gainmap-js#migrating-to-v400).

## Extends

- `MeshBasicNodeMaterial`

## Constructors

### Constructor

> **new GainMapDecoderMaterial**(`params`): `GainMapDecoderMaterial`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:38](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L38)

#### Parameters

##### params

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & `object`

#### Returns

`GainMapDecoderMaterial`

#### Overrides

`MeshBasicNodeMaterial.constructor`

## Accessors

### ~~gainMap~~

#### Get Signature

> **get** **gainMap**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:87](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L87)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

#### Set Signature

> **set** **gainMap**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:88](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L88)

##### Parameters

###### value

`Texture`

##### Returns

`void`

***

### ~~gainMapMax~~

#### Get Signature

> **get** **gainMapMax**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:132](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L132)

##### See

[GainMapMetadata.gainMapMax](../wiki/core.TypeAlias.GainMapMetadata#gainmapmax)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMax**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:136](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L136)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~gainMapMin~~

#### Get Signature

> **get** **gainMapMin**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:119](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L119)

##### See

[GainMapMetadata.gainMapMin](../wiki/core.TypeAlias.GainMapMetadata#gainmapmin)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gainMapMin**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:123](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L123)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~gamma~~

#### Get Signature

> **get** **gamma**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:145](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L145)

##### See

[GainMapMetadata.gamma](../wiki/core.TypeAlias.GainMapMetadata#gamma)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **gamma**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:149](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L149)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~hdrCapacityMax~~

#### Get Signature

> **get** **hdrCapacityMax**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:169](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L169)

##### See

[GainMapMetadata.hdrCapacityMax](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymax)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMax**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:170](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L170)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### ~~hdrCapacityMin~~

#### Get Signature

> **get** **hdrCapacityMin**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:159](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L159)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Remarks

Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **hdrCapacityMin**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:160](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L160)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### ~~maxDisplayBoost~~

#### Get Signature

> **get** **maxDisplayBoost**(): `number`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:179](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L179)

##### See

[GainmapDecodingParameters.maxDisplayBoost](../wiki/decode.TypeAlias.GainmapDecodingParameters#maxdisplayboost)

##### Remarks

Non Logarithmic space

##### Returns

`number`

#### Set Signature

> **set** **maxDisplayBoost**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:180](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L180)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### ~~offsetHdr~~

#### Get Signature

> **get** **offsetHdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:93](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L93)

##### See

[GainMapMetadata.offsetHdr](../wiki/core.TypeAlias.GainMapMetadata#offsethdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetHdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:97](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L97)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~offsetSdr~~

#### Get Signature

> **get** **offsetSdr**(): \[`number`, `number`, `number`\]

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:106](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L106)

##### See

[GainMapMetadata.offsetSdr](../wiki/core.TypeAlias.GainMapMetadata#offsetsdr)

##### Returns

\[`number`, `number`, `number`\]

#### Set Signature

> **set** **offsetSdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:110](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L110)

##### Parameters

###### value

\[`number`, `number`, `number`\]

##### Returns

`void`

***

### ~~sdr~~

#### Get Signature

> **get** **sdr**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:84](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L84)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

#### Set Signature

> **set** **sdr**(`value`): `void`

Defined in: [src/decode/webgpu/materials/GainMapDecoderMaterial.ts:85](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/webgpu/materials/GainMapDecoderMaterial.ts#L85)

##### Parameters

###### value

`Texture`

##### Returns

`void`
