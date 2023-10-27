# Class: GainMapDecoderMaterial

[index](../wiki/index).GainMapDecoderMaterial

## Hierarchy

- `ShaderMaterial`

  ↳ **`GainMapDecoderMaterial`**

## Table of contents

### Constructors

- [constructor](../wiki/index.GainMapDecoderMaterial#constructor)

### Accessors

- [maxDisplayBoost](../wiki/index.GainMapDecoderMaterial#maxdisplayboost)

## Constructors

### constructor

• **new GainMapDecoderMaterial**(`params`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`GainMapMetadata`](../wiki/index#gainmapmetadata) & [`GainmapDecodingParameters`](../wiki/index#gainmapdecodingparameters) & { `gainMap`: `Texture` ; `sdr`: `Texture`  } |

#### Overrides

ShaderMaterial.constructor

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:44](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/materials/GainMapDecoderMaterial.ts#L44)

## Accessors

### maxDisplayBoost

• `get` **maxDisplayBoost**(): `number`

#### Returns

`number`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:71](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/materials/GainMapDecoderMaterial.ts#L71)

• `set` **maxDisplayBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:72](https://github.com/MONOGRID/gainmap-js/blob/6c04bc9/src/materials/GainMapDecoderMaterial.ts#L72)
