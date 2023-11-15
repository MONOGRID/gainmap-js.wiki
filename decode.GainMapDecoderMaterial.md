# Class: GainMapDecoderMaterial

[decode](../wiki/decode).GainMapDecoderMaterial

A Material which is able to decode the Gainmap into a full HDR Representation

## Hierarchy

- `ShaderMaterial`

  ↳ **`GainMapDecoderMaterial`**

## Table of contents

### Constructors

- [constructor](../wiki/decode.GainMapDecoderMaterial#constructor)

### Accessors

- [gainMap](../wiki/decode.GainMapDecoderMaterial#gainmap)
- [gainMapMax](../wiki/decode.GainMapDecoderMaterial#gainmapmax)
- [gainMapMin](../wiki/decode.GainMapDecoderMaterial#gainmapmin)
- [gamma](../wiki/decode.GainMapDecoderMaterial#gamma)
- [hdrCapacityMax](../wiki/decode.GainMapDecoderMaterial#hdrcapacitymax)
- [hdrCapacityMin](../wiki/decode.GainMapDecoderMaterial#hdrcapacitymin)
- [maxDisplayBoost](../wiki/decode.GainMapDecoderMaterial#maxdisplayboost)
- [offsetHdr](../wiki/decode.GainMapDecoderMaterial#offsethdr)
- [offsetSdr](../wiki/decode.GainMapDecoderMaterial#offsetsdr)
- [sdr](../wiki/decode.GainMapDecoderMaterial#sdr)

## Constructors

### constructor

• **new GainMapDecoderMaterial**(`params`): [`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`GainMapMetadata`](../wiki/decode#gainmapmetadata) & [`GainmapDecodingParameters`](../wiki/decode#gainmapdecodingparameters) & \{ `gainMap`: `Texture` ; `sdr`: `Texture`  } |

#### Returns

[`GainMapDecoderMaterial`](../wiki/decode.GainMapDecoderMaterial)

#### Overrides

ShaderMaterial.constructor

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:56](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L56)

## Accessors

### gainMap

• `get` **gainMap**(): `Texture`

#### Returns

`Texture`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:89](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L89)

• `set` **gainMap**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Texture` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:90](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L90)

___

### gainMapMax

• `get` **gainMapMax**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.gainMapMax](../wiki/decode#gainmapmax)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:109](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L109)

• `set` **gainMapMax**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:110](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L110)

___

### gainMapMin

• `get` **gainMapMin**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.gainMapMin](../wiki/decode#gainmapmin)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:104](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L104)

• `set` **gainMapMin**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:105](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L105)

___

### gamma

• `get` **gamma**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.gamma](../wiki/decode#gamma)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:115](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L115)

• `set` **gamma**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:120](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L120)

___

### hdrCapacityMax

• `get` **hdrCapacityMax**(): `number`

#### Returns

`number`

**`See`**

[GainMapMetadata.hdrCapacityMin](../wiki/decode#hdrcapacitymin)

**`Remarks`**

Logarithmic space

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:141](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L141)

• `set` **hdrCapacityMax**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:142](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L142)

___

### hdrCapacityMin

• `get` **hdrCapacityMin**(): `number`

#### Returns

`number`

**`See`**

[GainMapMetadata.hdrCapacityMin](../wiki/decode#hdrcapacitymin)

**`Remarks`**

Logarithmic space

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:131](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L131)

• `set` **hdrCapacityMin**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:132](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L132)

___

### maxDisplayBoost

• `get` **maxDisplayBoost**(): `number`

#### Returns

`number`

**`See`**

[GainmapDecodingParameters.maxDisplayBoost](../wiki/decode#maxdisplayboost)

**`Remarks`**

Non Logarithmic space

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:151](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L151)

• `set` **maxDisplayBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:152](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L152)

___

### offsetHdr

• `get` **offsetHdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.offsetHdr](../wiki/decode#offsethdr)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:94](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L94)

• `set` **offsetHdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:95](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L95)

___

### offsetSdr

• `get` **offsetSdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.offsetSdr](../wiki/decode#offsetsdr)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:99](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L99)

• `set` **offsetSdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:100](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L100)

___

### sdr

• `get` **sdr**(): `Texture`

#### Returns

`Texture`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:86](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L86)

• `set` **sdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Texture` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:87](https://github.com/MONOGRID/gainmap-js/blob/dc96cc4/src/decode/materials/GainMapDecoderMaterial.ts#L87)
