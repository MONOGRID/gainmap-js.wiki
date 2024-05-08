# Class: SDRMaterial

[encode](../wiki/encode).SDRMaterial

A Material used to adjust the SDR representation of an HDR image

## Hierarchy

- `ShaderMaterial`

  ↳ **`SDRMaterial`**

## Table of contents

### Constructors

- [constructor](../wiki/encode.SDRMaterial#constructor)

### Accessors

- [brightness](../wiki/encode.SDRMaterial#brightness)
- [contrast](../wiki/encode.SDRMaterial#contrast)
- [exposure](../wiki/encode.SDRMaterial#exposure)
- [map](../wiki/encode.SDRMaterial#map)
- [saturation](../wiki/encode.SDRMaterial#saturation)
- [toneMapping](../wiki/encode.SDRMaterial#tonemapping)

## Constructors

### constructor

• **new SDRMaterial**(`params`): [`SDRMaterial`](../wiki/encode.SDRMaterial)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | `Object` |
| `params.map` | `Texture` |
| `params.toneMapping?` | `ToneMapping` |

#### Returns

[`SDRMaterial`](../wiki/encode.SDRMaterial)

#### Overrides

ShaderMaterial.constructor

#### Defined in

[src/encode/materials/SDRMaterial.ts:139](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L139)

## Accessors

### brightness

• `get` **brightness**(): `number`

#### Returns

`number`

#### Defined in

[src/encode/materials/SDRMaterial.ts:193](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L193)

• `set` **brightness**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/encode/materials/SDRMaterial.ts:194](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L194)

___

### contrast

• `get` **contrast**(): `number`

#### Returns

`number`

#### Defined in

[src/encode/materials/SDRMaterial.ts:199](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L199)

• `set` **contrast**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/encode/materials/SDRMaterial.ts:200](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L200)

___

### exposure

• `get` **exposure**(): `number`

#### Returns

`number`

#### Defined in

[src/encode/materials/SDRMaterial.ts:211](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L211)

• `set` **exposure**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/encode/materials/SDRMaterial.ts:212](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L212)

___

### map

• `get` **map**(): `Texture`

#### Returns

`Texture`

#### Defined in

[src/encode/materials/SDRMaterial.ts:217](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L217)

• `set` **map**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Texture` |

#### Returns

`void`

#### Defined in

[src/encode/materials/SDRMaterial.ts:218](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L218)

___

### saturation

• `get` **saturation**(): `number`

#### Returns

`number`

#### Defined in

[src/encode/materials/SDRMaterial.ts:205](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L205)

• `set` **saturation**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/encode/materials/SDRMaterial.ts:206](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L206)

___

### toneMapping

• `get` **toneMapping**(): `ToneMapping`

#### Returns

`ToneMapping`

#### Defined in

[src/encode/materials/SDRMaterial.ts:162](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L162)

• `set` **toneMapping**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `ToneMapping` |

#### Returns

`void`

#### Defined in

[src/encode/materials/SDRMaterial.ts:163](https://github.com/MONOGRID/gainmap-js/blob/e673744/src/encode/materials/SDRMaterial.ts#L163)
