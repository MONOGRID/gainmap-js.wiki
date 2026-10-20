[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / LoaderBaseShared

# Abstract Class: LoaderBaseShared\<TRenderer, TQuadRenderer, TMaterial, TUrl\>

Defined in: [src/decode/shared/Loader.ts:34](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L34)

Shared base class for loaders that extracts common logic

## Extends

- `Loader`\<`TQuadRenderer`, `TUrl`\>

## Type Parameters

### TRenderer

`TRenderer`

### TQuadRenderer

`TQuadRenderer`

### TMaterial

`TMaterial`

### TUrl

`TUrl` = `string`

## Constructors

### Constructor

> **new LoaderBaseShared**\<`TRenderer`, `TQuadRenderer`, `TMaterial`, `TUrl`\>(`config`, `manager?`): `LoaderBaseShared`\<`TRenderer`, `TQuadRenderer`, `TMaterial`, `TUrl`\>

Defined in: [src/decode/shared/Loader.ts:40](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L40)

#### Parameters

##### config

[`LoaderBaseConfig`](../wiki/decode.Interface.LoaderBaseConfig)\<`TRenderer`, `TQuadRenderer`, `TMaterial`\>

##### manager?

`LoadingManager`

#### Returns

`LoaderBaseShared`\<`TRenderer`, `TQuadRenderer`, `TMaterial`, `TUrl`\>

#### Overrides

`Loader<TQuadRenderer, TUrl>.constructor`

## Properties

### \_config

> `protected` **\_config**: [`LoaderBaseConfig`](../wiki/decode.Interface.LoaderBaseConfig)\<`TRenderer`, `TQuadRenderer`, `TMaterial`\>

Defined in: [src/decode/shared/Loader.ts:38](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L38)

***

### \_internalLoadingManager

> `protected` **\_internalLoadingManager**: `LoadingManager`

Defined in: [src/decode/shared/Loader.ts:37](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L37)

## Methods

### createTextures()

> `protected` **createTextures**(`sdrImage`, `gainMapImage`, `needsFlip`): `object`

Defined in: [src/decode/shared/Loader.ts:90](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L90)

#### Parameters

##### sdrImage

`HTMLImageElement` \| `ImageBitmap`

##### gainMapImage

`HTMLImageElement` \| `ImageBitmap` \| `undefined`

##### needsFlip

`boolean`

#### Returns

`object`

##### gainMap

> **gainMap**: `Texture`

##### sdr

> **sdr**: `Texture`

***

### prepareQuadRenderer()

> `protected` **prepareQuadRenderer**(): `TQuadRenderer`

Defined in: [src/decode/shared/Loader.ts:57](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L57)

#### Returns

`TQuadRenderer`

***

### processImages()

> `protected` **processImages**(`sdrBuffer`, `gainMapBuffer?`, `imageOrientation?`): `Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

Defined in: [src/decode/shared/Loader.ts:86](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L86)

#### Parameters

##### sdrBuffer

`ArrayBuffer`

##### gainMapBuffer?

`ArrayBuffer`

##### imageOrientation?

`"flipY"` \| `"from-image"`

#### Returns

`Promise`\<\{ `gainMapImage`: `HTMLImageElement` \| `ImageBitmap` \| `undefined`; `needsFlip`: `boolean`; `sdrImage`: `HTMLImageElement` \| `ImageBitmap`; \}\>

***

### setRenderer()

> **setRenderer**(`renderer`): `LoaderBaseShared`\<`TRenderer`, `TQuadRenderer`, `TMaterial`, `TUrl`\>

Defined in: [src/decode/shared/Loader.ts:47](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L47)

#### Parameters

##### renderer

`TRenderer`

#### Returns

`LoaderBaseShared`\<`TRenderer`, `TQuadRenderer`, `TMaterial`, `TUrl`\>

***

### setRenderTargetOptions()

> **setRenderTargetOptions**(`options`): `LoaderBaseShared`\<`TRenderer`, `TQuadRenderer`, `TMaterial`, `TUrl`\>

Defined in: [src/decode/shared/Loader.ts:52](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L52)

#### Parameters

##### options

[`QuadRendererTextureOptions`](../wiki/core.TypeAlias.QuadRendererTextureOptions)

#### Returns

`LoaderBaseShared`\<`TRenderer`, `TQuadRenderer`, `TMaterial`, `TUrl`\>

***

### updateQuadRenderer()

> `protected` **updateQuadRenderer**(`quadRenderer`, `sdrImage`, `gainMap`, `sdr`, `metadata`): `void`

Defined in: [src/decode/shared/Loader.ts:94](https://github.com/MONOGRID/gainmap-js/blob/c7a691fa080027fc08171931f6863896496d2c92/src/decode/shared/Loader.ts#L94)

#### Parameters

##### quadRenderer

`TQuadRenderer` & `object`

##### sdrImage

`HTMLImageElement` \| `ImageBitmap`

##### gainMap

`Texture`

##### sdr

`Texture`

##### metadata

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

#### Returns

`void`
