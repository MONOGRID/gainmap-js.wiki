# Class: GainMapDecoderMaterial

[index](../wiki/index).GainMapDecoderMaterial

A Material which is able to decode the Gainmap into a full HDR Representation

## Hierarchy

- `ShaderMaterial`

  ↳ **`GainMapDecoderMaterial`**

## Table of contents

### Constructors

- [constructor](../wiki/index.GainMapDecoderMaterial#constructor)

### Accessors

- [gainMap](../wiki/index.GainMapDecoderMaterial#gainmap)
- [gainMapMax](../wiki/index.GainMapDecoderMaterial#gainmapmax)
- [gainMapMin](../wiki/index.GainMapDecoderMaterial#gainmapmin)
- [gamma](../wiki/index.GainMapDecoderMaterial#gamma)
- [hdrCapacityMax](../wiki/index.GainMapDecoderMaterial#hdrcapacitymax)
- [hdrCapacityMin](../wiki/index.GainMapDecoderMaterial#hdrcapacitymin)
- [maxDisplayBoost](../wiki/index.GainMapDecoderMaterial#maxdisplayboost)
- [offsetHdr](../wiki/index.GainMapDecoderMaterial#offsethdr)
- [offsetSdr](../wiki/index.GainMapDecoderMaterial#offsetsdr)
- [sdr](../wiki/index.GainMapDecoderMaterial#sdr)

## Constructors

### constructor

• **new GainMapDecoderMaterial**(`params`): [`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`GainMapMetadata`](../wiki/index#gainmapmetadata) & [`GainmapDecodingParameters`](../wiki/index#gainmapdecodingparameters) & \{ `gainMap`: `Texture` ; `sdr`: `Texture`  } |

#### Returns

[`GainMapDecoderMaterial`](../wiki/index.GainMapDecoderMaterial)

#### Overrides

ShaderMaterial.constructor

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:54](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L54)

## Accessors

### gainMap

• `get` **gainMap**(): `Texture`

#### Returns

`Texture`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:87](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L87)

• `set` **gainMap**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Texture` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:88](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L88)

___

### gainMapMax

• `get` **gainMapMax**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

GainMapMetadata.gainMapMax

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:107](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L107)

• `set` **gainMapMax**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:108](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L108)

___

### gainMapMin

• `get` **gainMapMin**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

GainMapMetadata.gainMapMin

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:102](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L102)

• `set` **gainMapMin**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:103](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L103)

___

### gamma

• `get` **gamma**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

[GainmapEncodingParameters.gamma](../wiki/index#gamma)

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:113](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L113)

• `set` **gamma**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:118](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L118)

___

### hdrCapacityMax

• `get` **hdrCapacityMax**(): `number`

#### Returns

`number`

**`See`**

GainMapMetadata.hdrCapacityMin

**`Remarks`**

Logarithmic space

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:139](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L139)

• `set` **hdrCapacityMax**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:140](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L140)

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

[src/materials/GainMapDecoderMaterial.ts:129](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L129)

• `set` **hdrCapacityMin**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:130](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L130)

___

### maxDisplayBoost

• `get` **maxDisplayBoost**(): `number`

#### Returns

`number`

**`See`**

[GainmapDecodingParameters.maxDisplayBoost](../wiki/index#maxdisplayboost)

**`Remarks`**

Non Logarithmic space

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:149](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L149)

• `set` **maxDisplayBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:150](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L150)

___

### offsetHdr

• `get` **offsetHdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

GainMapMetadata.offsetHdr

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:92](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L92)

• `set` **offsetHdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:93](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L93)

___

### offsetSdr

• `get` **offsetSdr**(): [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

**`See`**

GainMapMetadata.offsetSdr

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:97](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L97)

• `set` **offsetSdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`number`, `number`, `number`] |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:98](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L98)

___

### sdr

• `get` **sdr**(): `Texture`

#### Returns

`Texture`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:84](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L84)

• `set` **sdr**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Texture` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:85](https://github.com/MONOGRID/gainmap-js/blob/7de9a93/src/materials/GainMapDecoderMaterial.ts#L85)
