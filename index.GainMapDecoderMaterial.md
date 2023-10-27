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

[src/materials/GainMapDecoderMaterial.ts:49](https://github.com/MONOGRID/gainmap-js/blob/a9f2a7e/src/materials/GainMapDecoderMaterial.ts#L49)

## Accessors

### maxDisplayBoost

• `get` **maxDisplayBoost**(): `number`

#### Returns

`number`

**`See`**

[GainmapDecodingParameters](../wiki/index#gainmapdecodingparameters)

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:79](https://github.com/MONOGRID/gainmap-js/blob/a9f2a7e/src/materials/GainMapDecoderMaterial.ts#L79)

• `set` **maxDisplayBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:80](https://github.com/MONOGRID/gainmap-js/blob/a9f2a7e/src/materials/GainMapDecoderMaterial.ts#L80)
