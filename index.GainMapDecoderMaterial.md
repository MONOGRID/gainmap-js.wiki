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

[src/materials/GainMapDecoderMaterial.ts:49](https://github.com/MONOGRID/gainmap-js/blob/fc82869/src/materials/GainMapDecoderMaterial.ts#L49)

## Accessors

### maxDisplayBoost

• `get` **maxDisplayBoost**(): `number`

#### Returns

`number`

**`See`**

[GainmapDecodingParameters](../wiki/index#gainmapdecodingparameters)

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:82](https://github.com/MONOGRID/gainmap-js/blob/fc82869/src/materials/GainMapDecoderMaterial.ts#L82)

• `set` **maxDisplayBoost**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/GainMapDecoderMaterial.ts:83](https://github.com/MONOGRID/gainmap-js/blob/fc82869/src/materials/GainMapDecoderMaterial.ts#L83)
