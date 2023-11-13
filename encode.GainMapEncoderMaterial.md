# Class: GainMapEncoderMaterial

[encode](../wiki/encode).GainMapEncoderMaterial

A Material which is able to encode a gainmap

## Hierarchy

- `ShaderMaterial`

  ↳ **`GainMapEncoderMaterial`**

## Table of contents

### Constructors

- [constructor](../wiki/encode.GainMapEncoderMaterial#constructor)

### Accessors

- [gainMapMax](../wiki/encode.GainMapEncoderMaterial#gainmapmax)
- [gainMapMin](../wiki/encode.GainMapEncoderMaterial#gainmapmin)
- [gamma](../wiki/encode.GainMapEncoderMaterial#gamma)
- [hdrCapacityMax](../wiki/encode.GainMapEncoderMaterial#hdrcapacitymax)
- [hdrCapacityMin](../wiki/encode.GainMapEncoderMaterial#hdrcapacitymin)
- [maxContentBoost](../wiki/encode.GainMapEncoderMaterial#maxcontentboost)
- [minContentBoost](../wiki/encode.GainMapEncoderMaterial#mincontentboost)
- [offsetHdr](../wiki/encode.GainMapEncoderMaterial#offsethdr)
- [offsetSdr](../wiki/encode.GainMapEncoderMaterial#offsetsdr)

## Constructors

### constructor

• **new GainMapEncoderMaterial**(`params`): [`GainMapEncoderMaterial`](../wiki/encode.GainMapEncoderMaterial)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | \{ `hdr`: `Texture` ; `sdr`: `Texture`  } & [`GainmapEncodingParameters`](../wiki/encode#gainmapencodingparameters) |

#### Returns

[`GainMapEncoderMaterial`](../wiki/encode.GainMapEncoderMaterial)

#### Overrides

ShaderMaterial.constructor

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:56](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L56)

## Accessors

### gainMapMax

• `get` **gainMapMax**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.gainMapMax](../wiki/decode#gainmapmax)

**`Remarks`**

Logarithmic space

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:151](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L151)

___

### gainMapMin

• `get` **gainMapMin**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.gainMapMin](../wiki/decode#gainmapmin)

**`Remarks`**

Logarithmic space

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:146](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L146)

___

### gamma

• `get` **gamma**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainmapEncodingParameters.gamma](../wiki/encode#gamma)

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:98](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L98)

• `set` **gamma**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:99](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L99)

___

### hdrCapacityMax

• `get` **hdrCapacityMax**(): `number`

#### Returns

`number`

**`See`**

[GainMapMetadata.hdrCapacityMax](../wiki/decode#hdrcapacitymax)

**`Remarks`**

Logarithmic space

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:162](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L162)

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

[src/encode/materials/GainMapEncoderMaterial.ts:157](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L157)

___

### maxContentBoost

• `get` **maxContentBoost**(): `number`

#### Returns

`number`

**`See`**

[GainmapEncodingParameters.maxContentBoost](../wiki/encode#maxcontentboost)

**`Remarks`**

Non logarithmic space

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:136](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L136)

• `set` **maxContentBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:137](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L137)

___

### minContentBoost

• `get` **minContentBoost**(): `number`

#### Returns

`number`

**`See`**

[GainmapEncodingParameters.minContentBoost](../wiki/encode#mincontentboost)

**`Remarks`**

Non logarithmic space

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:126](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L126)

• `set` **minContentBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:127](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L127)

___

### offsetHdr

• `get` **offsetHdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainmapEncodingParameters.offsetHdr](../wiki/encode#offsethdr)

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:107](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L107)

• `set` **offsetHdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:108](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L108)

___

### offsetSdr

• `get` **offsetSdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainmapEncodingParameters.offsetSdr](../wiki/encode#offsetsdr)

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:116](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L116)

• `set` **offsetSdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:117](https://github.com/MONOGRID/gainmap-js/blob/0030dca/src/encode/materials/GainMapEncoderMaterial.ts#L117)
