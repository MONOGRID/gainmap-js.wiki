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

• **new GainMapEncoderMaterial**(`params`): [`GainMapEncoderMaterial`](../wiki/index.GainMapEncoderMaterial)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | \{ `hdr`: `Texture` ; `sdr`: `Texture`  } & [`GainmapEncodingParameters`](../wiki/index#gainmapencodingparameters) |

#### Returns

[`GainMapEncoderMaterial`](../wiki/index.GainMapEncoderMaterial)

#### Overrides

ShaderMaterial.constructor

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:58](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L58)

## Accessors

### gainMapMax

• `get` **gainMapMax**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

GainMapMetadata.gainMapMax

**`Remarks`**

Logarithmic space

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:153](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L153)

___

### gainMapMin

• `get` **gainMapMin**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

GainMapMetadata.gainMapMin

**`Remarks`**

Logarithmic space

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:148](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L148)

___

### gamma

• `get` **gamma**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainmapEncodingParameters.gamma](../wiki/index#gamma)

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:100](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L100)

• `set` **gamma**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:101](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L101)

___

### hdrCapacityMax

• `get` **hdrCapacityMax**(): `number`

#### Returns

`number`

**`See`**

GainMapMetadata.hdrCapacityMax

**`Remarks`**

Logarithmic space

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:164](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L164)

___

### hdrCapacityMin

• `get` **hdrCapacityMin**(): `number`

#### Returns

`number`

**`See`**

GainMapMetadata.hdrCapacityMin

**`Remarks`**

Logarithmic space

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:159](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L159)

___

### maxContentBoost

• `get` **maxContentBoost**(): `number`

#### Returns

`number`

**`See`**

[GainmapEncodingParameters.maxContentBoost](../wiki/index#maxcontentboost)

**`Remarks`**

Non logarithmic space

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:138](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L138)

• `set` **maxContentBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:139](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L139)

___

### minContentBoost

• `get` **minContentBoost**(): `number`

#### Returns

`number`

**`See`**

[GainmapEncodingParameters.minContentBoost](../wiki/index#mincontentboost)

**`Remarks`**

Non logarithmic space

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:128](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L128)

• `set` **minContentBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:129](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L129)

___

### offsetHdr

• `get` **offsetHdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainmapEncodingParameters.offsetHdr](../wiki/index#offsethdr)

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:109](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L109)

• `set` **offsetHdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:110](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L110)

___

### offsetSdr

• `get` **offsetSdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainmapEncodingParameters.offsetSdr](../wiki/index#offsetsdr)

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:118](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L118)

• `set` **offsetSdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapEncoderMaterial.ts:119](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/GainMapEncoderMaterial.ts#L119)
