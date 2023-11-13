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

[src/decode/materials/GainMapDecoderMaterial.ts:50](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L50)

## Accessors

### gainMap

• `get` **gainMap**(): `Texture`

#### Returns

`Texture`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:83](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L83)

• `set` **gainMap**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Texture` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:84](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L84)

___

### gainMapMax

• `get` **gainMapMax**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.gainMapMax](../wiki/decode#gainmapmax)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:103](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L103)

• `set` **gainMapMax**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:104](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L104)

___

### gainMapMin

• `get` **gainMapMin**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.gainMapMin](../wiki/decode#gainmapmin)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:98](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L98)

• `set` **gainMapMin**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:99](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L99)

___

### gamma

• `get` **gamma**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.gamma](../wiki/decode#gamma)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:109](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L109)

• `set` **gamma**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:114](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L114)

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

[src/decode/materials/GainMapDecoderMaterial.ts:135](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L135)

• `set` **hdrCapacityMax**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:136](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L136)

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

[src/decode/materials/GainMapDecoderMaterial.ts:125](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L125)

• `set` **hdrCapacityMin**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:126](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L126)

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

[src/decode/materials/GainMapDecoderMaterial.ts:145](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L145)

• `set` **maxDisplayBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:146](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L146)

___

### offsetHdr

• `get` **offsetHdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.offsetHdr](../wiki/decode#offsethdr)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:88](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L88)

• `set` **offsetHdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:89](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L89)

___

### offsetSdr

• `get` **offsetSdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainMapMetadata.offsetSdr](../wiki/decode#offsetsdr)

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:93](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L93)

• `set` **offsetSdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:94](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L94)

___

### sdr

• `get` **sdr**(): `Texture`

#### Returns

`Texture`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:80](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L80)

• `set` **sdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Texture` |

#### Returns

`void`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:81](https://github.com/MONOGRID/gainmap-js/blob/58fb5ea/src/decode/materials/GainMapDecoderMaterial.ts#L81)
