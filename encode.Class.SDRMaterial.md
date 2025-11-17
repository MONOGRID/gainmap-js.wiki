[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / SDRMaterial

# Class: SDRMaterial

Defined in: [src/encode/materials/SDRMaterial.ts:128](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L128)

A Material used to adjust the SDR representation of an HDR image

## Extends

- `ShaderMaterial`

## Constructors

### Constructor

> **new SDRMaterial**(`params`): `SDRMaterial`

Defined in: [src/encode/materials/SDRMaterial.ts:139](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L139)

#### Parameters

##### params

###### map

`Texture`

###### toneMapping?

`ToneMapping`

#### Returns

`SDRMaterial`

#### Overrides

`ShaderMaterial.constructor`

## Accessors

### brightness

#### Get Signature

> **get** **brightness**(): `number`

Defined in: [src/encode/materials/SDRMaterial.ts:193](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L193)

##### Returns

`number`

#### Set Signature

> **set** **brightness**(`value`): `void`

Defined in: [src/encode/materials/SDRMaterial.ts:194](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L194)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### contrast

#### Get Signature

> **get** **contrast**(): `number`

Defined in: [src/encode/materials/SDRMaterial.ts:199](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L199)

##### Returns

`number`

#### Set Signature

> **set** **contrast**(`value`): `void`

Defined in: [src/encode/materials/SDRMaterial.ts:200](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L200)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### exposure

#### Get Signature

> **get** **exposure**(): `number`

Defined in: [src/encode/materials/SDRMaterial.ts:211](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L211)

##### Returns

`number`

#### Set Signature

> **set** **exposure**(`value`): `void`

Defined in: [src/encode/materials/SDRMaterial.ts:212](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L212)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### map

#### Get Signature

> **get** **map**(): `Texture`\<`unknown`\>

Defined in: [src/encode/materials/SDRMaterial.ts:217](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L217)

##### Returns

`Texture`\<`unknown`\>

#### Set Signature

> **set** **map**(`value`): `void`

Defined in: [src/encode/materials/SDRMaterial.ts:218](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L218)

##### Parameters

###### value

`Texture`

##### Returns

`void`

***

### saturation

#### Get Signature

> **get** **saturation**(): `number`

Defined in: [src/encode/materials/SDRMaterial.ts:205](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L205)

##### Returns

`number`

#### Set Signature

> **set** **saturation**(`value`): `void`

Defined in: [src/encode/materials/SDRMaterial.ts:206](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L206)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### toneMapping

#### Get Signature

> **get** **toneMapping**(): `ToneMapping`

Defined in: [src/encode/materials/SDRMaterial.ts:162](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L162)

##### Returns

`ToneMapping`

#### Set Signature

> **set** **toneMapping**(`value`): `void`

Defined in: [src/encode/materials/SDRMaterial.ts:163](https://github.com/MONOGRID/gainmap-js/blob/36213c8e393f31aeca378244f614057b33fe4d61/src/encode/materials/SDRMaterial.ts#L163)

##### Parameters

###### value

`ToneMapping`

##### Returns

`void`
