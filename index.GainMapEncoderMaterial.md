# Class: GainMapEncoderMaterial

[index](../wiki/index).GainMapEncoderMaterial

A Material which is able to encode a gainmap

## Hierarchy

- `ShaderMaterial`

  ↳ **`GainMapEncoderMaterial`**

## Table of contents

### Constructors

- [constructor](../wiki/index.GainMapEncoderMaterial#constructor)

### Accessors

- [gainMapMax](../wiki/index.GainMapEncoderMaterial#gainmapmax)
- [gainMapMin](../wiki/index.GainMapEncoderMaterial#gainmapmin)
- [gamma](../wiki/index.GainMapEncoderMaterial#gamma)
- [hdrCapacityMax](../wiki/index.GainMapEncoderMaterial#hdrcapacitymax)
- [hdrCapacityMin](../wiki/index.GainMapEncoderMaterial#hdrcapacitymin)
- [maxContentBoost](../wiki/index.GainMapEncoderMaterial#maxcontentboost)
- [minContentBoost](../wiki/index.GainMapEncoderMaterial#mincontentboost)
- [offsetHdr](../wiki/index.GainMapEncoderMaterial#offsethdr)
- [offsetSdr](../wiki/index.GainMapEncoderMaterial#offsetsdr)

## Constructors

### constructor

• **new GainMapEncoderMaterial**(`params`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | { `hdr`: `Texture` ; `sdr`: `Texture`  } & [`GainmapEncodingParameters`](../wiki/index#gainmapencodingparameters) |

#### Overrides

ShaderMaterial.constructor

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:54](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L54)

## Accessors

### gainMapMax

• `get` **gainMapMax**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:130](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L130)

___

### gainMapMin

• `get` **gainMapMin**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:129](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L129)

___

### gamma

• `get` **gamma**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:93](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L93)

• `set` **gamma**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:94](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L94)

___

### hdrCapacityMax

• `get` **hdrCapacityMax**(): `number`

#### Returns

`number`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:132](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L132)

___

### hdrCapacityMin

• `get` **hdrCapacityMin**(): `number`

#### Returns

`number`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:131](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L131)

___

### maxContentBoost

• `get` **maxContentBoost**(): `number`

Non logarithmic space

#### Returns

`number`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:123](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L123)

• `set` **maxContentBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:124](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L124)

___

### minContentBoost

• `get` **minContentBoost**(): `number`

Non logarithmic space

#### Returns

`number`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:114](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L114)

• `set` **minContentBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:115](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L115)

___

### offsetHdr

• `get` **offsetHdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:99](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L99)

• `set` **offsetHdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:100](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L100)

___

### offsetSdr

• `get` **offsetSdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:105](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L105)

• `set` **offsetSdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:106](https://github.com/MONOGRID/gainmap-js/blob/09fbd9a/src/materials/GainMapEncoderMaterial.ts#L106)
