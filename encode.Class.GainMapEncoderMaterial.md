[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / GainMapEncoderMaterial

# Class: GainMapEncoderMaterial

A Material which is able to encode a gainmap

## Extends

- `ShaderMaterial`

## Constructors

### new GainMapEncoderMaterial()

> **new GainMapEncoderMaterial**(`params`): [`GainMapEncoderMaterial`](../wiki/encode.Class.GainMapEncoderMaterial)

#### Parameters

• **params**: `object` & [`GainmapEncodingParameters`](../wiki/encode.TypeAlias.GainmapEncodingParameters)

#### Returns

[`GainMapEncoderMaterial`](../wiki/encode.Class.GainMapEncoderMaterial)

#### Overrides

`ShaderMaterial.constructor`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:56](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L56)

## Accessors

### gainMapMax

> `get` **gainMapMax**(): [`number`, `number`, `number`]

#### See

GainMapMetadata.gainMapMax

#### Remarks

Logarithmic space

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:151](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L151)

***

### gainMapMin

> `get` **gainMapMin**(): [`number`, `number`, `number`]

#### See

GainMapMetadata.gainMapMin

#### Remarks

Logarithmic space

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:146](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L146)

***

### gamma

> `get` **gamma**(): [`number`, `number`, `number`]

#### See

GainmapEncodingParameters.gamma

> `set` **gamma**(`value`): `void`

#### Parameters

• **value**: [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:98](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L98)

***

### hdrCapacityMax

> `get` **hdrCapacityMax**(): `number`

#### See

GainMapMetadata.hdrCapacityMax

#### Remarks

Logarithmic space

#### Returns

`number`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:162](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L162)

***

### hdrCapacityMin

> `get` **hdrCapacityMin**(): `number`

#### See

GainMapMetadata.hdrCapacityMin

#### Remarks

Logarithmic space

#### Returns

`number`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:157](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L157)

***

### maxContentBoost

> `get` **maxContentBoost**(): `number`

#### See

GainmapEncodingParameters.maxContentBoost

#### Remarks

Non logarithmic space

> `set` **maxContentBoost**(`value`): `void`

#### Parameters

• **value**: `number`

#### Returns

`number`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:136](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L136)

***

### minContentBoost

> `get` **minContentBoost**(): `number`

#### See

GainmapEncodingParameters.minContentBoost

#### Remarks

Non logarithmic space

> `set` **minContentBoost**(`value`): `void`

#### Parameters

• **value**: `number`

#### Returns

`number`

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:126](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L126)

***

### offsetHdr

> `get` **offsetHdr**(): [`number`, `number`, `number`]

#### See

GainmapEncodingParameters.offsetHdr

> `set` **offsetHdr**(`value`): `void`

#### Parameters

• **value**: [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:107](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L107)

***

### offsetSdr

> `get` **offsetSdr**(): [`number`, `number`, `number`]

#### See

GainmapEncodingParameters.offsetSdr

> `set` **offsetSdr**(`value`): `void`

#### Parameters

• **value**: [`number`, `number`, `number`]

#### Returns

[`number`, `number`, `number`]

#### Defined in

[src/encode/materials/GainMapEncoderMaterial.ts:116](https://github.com/MONOGRID/gainmap-js/blob/0dab13e3d39b4f2d3232fa1871d8a5f6cfca8655/src/encode/materials/GainMapEncoderMaterial.ts#L116)
