[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / GainMapDecoderMaterial

# Class: GainMapDecoderMaterial

A Material which is able to decode the Gainmap into a full HDR Representation

## Extends

- `ShaderMaterial`

## Constructors

### new GainMapDecoderMaterial()

> **new GainMapDecoderMaterial**(`params`): [`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)

#### Parameters

• **params**: [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata) & [`GainmapDecodingParameters`](../wiki/decode.TypeAlias.GainmapDecodingParameters) & `object`

#### Returns

[`GainMapDecoderMaterial`](../wiki/decode.Class.GainMapDecoderMaterial)

#### Overrides

`ShaderMaterial.constructor`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:56](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L56)

## Accessors

### gainMap

> `get` **gainMap**(): `Texture`

> `set` **gainMap**(`value`): `void`

#### Parameters

• **value**: `Texture`

#### Returns

`Texture`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:89](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L89)

***

### gainMapMax

> `get` **gainMapMax**(): [`number`, `number`, `number`]

#### See

GainMapMetadata.gainMapMax

> `set` **gainMapMax**(`value`): `void`

#### Parameters

• **value**: [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:109](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L109)

***

### gainMapMin

> `get` **gainMapMin**(): [`number`, `number`, `number`]

#### See

GainMapMetadata.gainMapMin

> `set` **gainMapMin**(`value`): `void`

#### Parameters

• **value**: [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:104](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L104)

***

### gamma

> `get` **gamma**(): [`number`, `number`, `number`]

#### See

GainMapMetadata.gamma

> `set` **gamma**(`value`): `void`

#### Parameters

• **value**: [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:115](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L115)

***

### hdrCapacityMax

> `get` **hdrCapacityMax**(): `number`

#### See

GainMapMetadata.hdrCapacityMin

#### Remarks

Logarithmic space

> `set` **hdrCapacityMax**(`value`): `void`

#### Parameters

• **value**: `number`

#### Returns

`number`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:141](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L141)

***

### hdrCapacityMin

> `get` **hdrCapacityMin**(): `number`

#### See

GainMapMetadata.hdrCapacityMin

#### Remarks

Logarithmic space

> `set` **hdrCapacityMin**(`value`): `void`

#### Parameters

• **value**: `number`

#### Returns

`number`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:131](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L131)

***

### maxDisplayBoost

> `get` **maxDisplayBoost**(): `number`

#### See

GainmapDecodingParameters.maxDisplayBoost

#### Remarks

Non Logarithmic space

> `set` **maxDisplayBoost**(`value`): `void`

#### Parameters

• **value**: `number`

#### Returns

`number`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:151](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L151)

***

### offsetHdr

> `get` **offsetHdr**(): [`number`, `number`, `number`]

#### See

GainMapMetadata.offsetHdr

> `set` **offsetHdr**(`value`): `void`

#### Parameters

• **value**: [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:94](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L94)

***

### offsetSdr

> `get` **offsetSdr**(): [`number`, `number`, `number`]

#### See

GainMapMetadata.offsetSdr

> `set` **offsetSdr**(`value`): `void`

#### Parameters

• **value**: [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:99](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L99)

***

### sdr

> `get` **sdr**(): `Texture`

> `set` **sdr**(`value`): `void`

#### Parameters

• **value**: `Texture`

#### Returns

`Texture`

#### Defined in

[src/decode/materials/GainMapDecoderMaterial.ts:86](https://github.com/MONOGRID/gainmap-js/blob/ac7fbf99e59ac037474fa3419eee8e70caaf5b37/src/decode/materials/GainMapDecoderMaterial.ts#L86)
