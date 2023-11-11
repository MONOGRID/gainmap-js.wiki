# Class: SDRMaterial

[index](../wiki/index).SDRMaterial

A Material used to adjust the SDR representation of an HDR image

## Hierarchy

- `ShaderMaterial`

  ↳ **`SDRMaterial`**

## Table of contents

### Constructors

- [constructor](../wiki/index.SDRMaterial#constructor)

### Accessors

- [brightness](../wiki/index.SDRMaterial#brightness)
- [contrast](../wiki/index.SDRMaterial#contrast)
- [exposure](../wiki/index.SDRMaterial#exposure)
- [map](../wiki/index.SDRMaterial#map)
- [saturation](../wiki/index.SDRMaterial#saturation)
- [toneMapping](../wiki/index.SDRMaterial#tonemapping)

## Constructors

### constructor

• **new SDRMaterial**(`params`): [`SDRMaterial`](../wiki/index.SDRMaterial)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | `Object` |
| `params.map` | `Texture` |
| `params.toneMapping?` | `ToneMapping` |

#### Returns

[`SDRMaterial`](../wiki/index.SDRMaterial)

#### Overrides

ShaderMaterial.constructor

#### Defined in

[src/materials/SDRMaterial.ts:139](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L139)

## Accessors

### brightness

• `get` **brightness**(): `number`

#### Returns

`number`

#### Defined in

[src/materials/SDRMaterial.ts:185](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L185)

• `set` **brightness**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/SDRMaterial.ts:186](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L186)

___

### contrast

• `get` **contrast**(): `number`

#### Returns

`number`

#### Defined in

[src/materials/SDRMaterial.ts:191](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L191)

• `set` **contrast**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/SDRMaterial.ts:192](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L192)

___

### exposure

• `get` **exposure**(): `number`

#### Returns

`number`

#### Defined in

[src/materials/SDRMaterial.ts:203](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L203)

• `set` **exposure**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/SDRMaterial.ts:204](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L204)

___

### map

• `get` **map**(): `Texture`

#### Returns

`Texture`

#### Defined in

[src/materials/SDRMaterial.ts:209](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L209)

• `set` **map**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Texture` |

#### Returns

`void`

#### Defined in

[src/materials/SDRMaterial.ts:210](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L210)

___

### saturation

• `get` **saturation**(): `number`

#### Returns

`number`

#### Defined in

[src/materials/SDRMaterial.ts:197](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L197)

• `set` **saturation**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[src/materials/SDRMaterial.ts:198](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L198)

___

### toneMapping

• `get` **toneMapping**(): `ToneMapping`

#### Returns

`ToneMapping`

#### Defined in

[src/materials/SDRMaterial.ts:162](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L162)

• `set` **toneMapping**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `ToneMapping` |

#### Returns

`void`

#### Defined in

[src/materials/SDRMaterial.ts:163](https://github.com/MONOGRID/gainmap-js/blob/e9752a3/src/materials/SDRMaterial.ts#L163)
