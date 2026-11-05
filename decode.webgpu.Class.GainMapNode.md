[@monogrid/gainmap-js](../wiki/modules) / [decode/webgpu](../wiki/decode.webgpu) / GainMapNode

# Class: GainMapNode

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:71](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L71)

A TSL texture node holding the HDR image decoded from an SDR image + gain map.

The decode runs on the GPU into a HalfFloat render target, and only when something changed
(textures loaded/swapped or any uniform value changed): sampling the node costs a single
texture read, like any other texture.

The node updates itself before rendering whenever it is part of a rendered node graph
(material, `scene.backgroundNode`, ...). When only its texture is used (`node.value`,
e.g. `scene.environment = node.value`) call [GainMapNode.decode](../wiki/#decode) yourself.

Re-decoding also flags the texture for PMREM regeneration,
so environment maps are recomputed only when the image actually changes.

`node.value` gets its final size once loaded: three.js PMREMs don't follow texture resizes,
so assign it to `scene.environment` (or `pmremTexture()`) after load.

## Example

```ts
import { GainMapNode } from '@monogrid/gainmap-js/webgpu'
import { equirectUV } from 'three/tsl'

const hdr = new GainMapNode()
  .setTextures(sdrTexture, gainMapTexture)
  .setMetadata(metadata)

material.colorNode = hdr
scene.backgroundNode = hdr.sample(equirectUV())
hdr.maxDisplayBoost.value = 2 // re-decodes once, on the next frame
```

## Extends

- [`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)

## Constructors

### Constructor

> **new GainMapNode**(): `GainMapNode`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:83](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L83)

#### Returns

`GainMapNode`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`constructor`](../wiki/decode.webgpu.Class.RenderTargetNode#constructor)

## Properties

### \_material

> `protected` **\_material**: `NodeMaterial`

Defined in: [src/core/webgpu/RenderTargetNode.ts:42](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L42)

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_material`](../wiki/decode.webgpu.Class.RenderTargetNode#_material)

***

### \_quadMesh

> `protected` **\_quadMesh**: `QuadMesh`

Defined in: [src/core/webgpu/RenderTargetNode.ts:41](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L41)

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_quadMesh`](../wiki/decode.webgpu.Class.RenderTargetNode#_quadmesh)

***

### renderTarget

> `readonly` **renderTarget**: `RenderTarget`

Defined in: [src/core/webgpu/RenderTargetNode.ts:33](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L33)

The render target holding the result

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`renderTarget`](../wiki/decode.webgpu.Class.RenderTargetNode#rendertarget)

***

### revision

> **revision**: `number` = `0`

Defined in: [src/core/webgpu/RenderTargetNode.ts:39](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L39)

Incremented every time the render target is rendered,
nodes depending on this one use it to know when to render again

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`revision`](../wiki/decode.webgpu.Class.RenderTargetNode#revision)

***

### uniforms

> `readonly` **uniforms**: [`GainMapNodeUniforms`](../wiki/decode.webgpu.TypeAlias.GainMapNodeUniforms)

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:77](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L77)

Shared textures and uniforms

## Accessors

### gainMap

#### Get Signature

> **get** **gainMap**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:118](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L118)

The gain map recovery texture (linear)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

***

### gainMapMax

#### Get Signature

> **get** **gainMapMax**(): `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:129](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L129)

##### See

[GainMapMetadata.gainMapMax](../wiki/core.TypeAlias.GainMapMetadata#gainmapmax)

##### Returns

`UniformNode`\<`"vec3"`, `Vector3`\>

***

### gainMapMin

#### Get Signature

> **get** **gainMapMin**(): `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:127](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L127)

##### See

[GainMapMetadata.gainMapMin](../wiki/core.TypeAlias.GainMapMetadata#gainmapmin)

##### Returns

`UniformNode`\<`"vec3"`, `Vector3`\>

***

### gamma

#### Get Signature

> **get** **gamma**(): `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:121](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L121)

##### See

[GainMapMetadata.gamma](../wiki/core.TypeAlias.GainMapMetadata#gamma)

##### Returns

`UniformNode`\<`"vec3"`, `Vector3`\>

***

### hdrCapacityMax

#### Get Signature

> **get** **hdrCapacityMax**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:133](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L133)

##### See

[GainMapMetadata.hdrCapacityMax](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymax)

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### hdrCapacityMin

#### Get Signature

> **get** **hdrCapacityMin**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:131](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L131)

##### See

[GainMapMetadata.hdrCapacityMin](../wiki/core.TypeAlias.GainMapMetadata#hdrcapacitymin)

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:147](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L147)

Height of the SDR image, 0 until loaded

##### Returns

`number`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`height`](../wiki/decode.webgpu.Class.RenderTargetNode#height)

***

### maxDisplayBoost

#### Get Signature

> **get** **maxDisplayBoost**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:138](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L138)

##### See

[GainmapDecodingParameters.maxDisplayBoost](../wiki/decode.TypeAlias.GainmapDecodingParameters#maxdisplayboost)

##### Remarks

Non Logarithmic space

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### offsetHdr

#### Get Signature

> **get** **offsetHdr**(): `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:125](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L125)

##### See

[GainMapMetadata.offsetHdr](../wiki/core.TypeAlias.GainMapMetadata#offsethdr)

##### Returns

`UniformNode`\<`"vec3"`, `Vector3`\>

***

### offsetSdr

#### Get Signature

> **get** **offsetSdr**(): `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:123](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L123)

##### See

[GainMapMetadata.offsetSdr](../wiki/core.TypeAlias.GainMapMetadata#offsetsdr)

##### Returns

`UniformNode`\<`"vec3"`, `Vector3`\>

***

### sdr

#### Get Signature

> **get** **sdr**(): `Texture`\<`unknown`, `TextureEventMap`\>

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:116](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L116)

The SDR rendition texture (sRGB)

##### Returns

`Texture`\<`unknown`, `TextureEventMap`\>

***

### value

#### Get Signature

> **get** **value**(): `Texture`

Defined in: [src/core/webgpu/RenderTargetNode.ts:139](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L139)

##### Returns

`Texture`

#### Set Signature

> **set** **value**(`value`): `void`

Defined in: [src/core/webgpu/RenderTargetNode.ts:133](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L133)

##### Parameters

###### value

`Texture`

##### Returns

`void`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`value`](../wiki/decode.webgpu.Class.RenderTargetNode#value)

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:141](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L141)

Width of the SDR image, 0 until loaded

##### Returns

`number`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`width`](../wiki/decode.webgpu.Class.RenderTargetNode#width)

***

### type

#### Get Signature

> **get** `static` **type**(): `string`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:72](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L72)

##### Returns

`string`

## Methods

### \_getDependencies()

> `protected` **\_getDependencies**(): [`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)[]

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:201](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L201)

Render target nodes read by this node, rendered (if needed) before this one

#### Returns

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)[]

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_getDependencies`](../wiki/decode.webgpu.Class.RenderTargetNode#_getdependencies)

***

### \_getState()

> `protected` **\_getState**(): `number`[]

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:191](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L191)

Values the result depends on, compared with `===` to the ones of the last render

#### Returns

`number`[]

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_getState`](../wiki/decode.webgpu.Class.RenderTargetNode#_getstate)

***

### \_onRender()

> `protected` **\_onRender**(): `void`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:208](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L208)

Called after the render target has been rendered

#### Returns

`void`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_onRender`](../wiki/decode.webgpu.Class.RenderTargetNode#_onrender)

***

### clone()

> **clone**(): `GainMapNode`

Defined in: [src/core/webgpu/RenderTargetNode.ts:147](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L147)

Clones created by `sample()` & co. are plain TextureNodes reading this node's texture,
they keep it updated before rendering as well

#### Returns

`GainMapNode`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`clone`](../wiki/decode.webgpu.Class.RenderTargetNode#clone)

***

### decode()

> **decode**(`renderer`): `boolean`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:220](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L220)

Decodes the image into [GainMapNode.renderTarget](../wiki/decode.webgpu.Class.RenderTargetNode#rendertarget), only if something changed since the last decode.

Called automatically when the node is part of a rendered node graph.

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`boolean`

`true` if the image was decoded

***

### dispose()

> **dispose**(): `void`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:238](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L238)

Disposes the render target, the SDR and gain map textures
(unless they belong to other render target nodes)

#### Returns

`void`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`dispose`](../wiki/decode.webgpu.Class.RenderTargetNode#dispose)

***

### invalidate()

> **invalidate**(): `GainMapNode`

Defined in: [src/core/webgpu/RenderTargetNode.ts:87](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L87)

Forces a render the next time [RenderTargetNode.render](../wiki/decode.webgpu.Class.RenderTargetNode#render) is called,
use it when something the node can't track changed (e.g. a custom input node)

#### Returns

`GainMapNode`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`invalidate`](../wiki/decode.webgpu.Class.RenderTargetNode#invalidate)

***

### render()

> **render**(`renderer`): `boolean`

Defined in: [src/core/webgpu/RenderTargetNode.ts:100](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/core/webgpu/RenderTargetNode.ts#L100)

Renders into [RenderTargetNode.renderTarget](../wiki/decode.webgpu.Class.RenderTargetNode#rendertarget), only if something changed since the last render.

Called automatically when the node is part of a rendered node graph.

#### Parameters

##### renderer

`WebGPURenderer`

#### Returns

`boolean`

`true` if the render target was rendered

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`render`](../wiki/decode.webgpu.Class.RenderTargetNode#render)

***

### setMetadata()

> **setMetadata**(`metadata`): `GainMapNode`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:178](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L178)

Copies the gain map metadata into the uniforms.
Also sets `maxDisplayBoost` to fully restore the HDR range.

#### Parameters

##### metadata

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

#### Returns

`GainMapNode`

***

### setTextures()

> **setTextures**(`sdr`, `gainMap`): `GainMapNode`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:162](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L162)

Sets the SDR and gain map textures.
The SDR texture is expected in sRGB color space, the gain map in linear.

Render target nodes (e.g. the `sdr` and `gainMap` nodes of a `GainMapEncoder`) are accepted as well:
they are rendered before decoding and the image is decoded again whenever they change.

#### Parameters

##### sdr

`Texture`\<`unknown`, `TextureEventMap`\> \| [`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)

##### gainMap

`Texture`\<`unknown`, `TextureEventMap`\> \| [`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)

#### Returns

`GainMapNode`

***

### updateBefore()

> **updateBefore**(`frame`): `undefined`

Defined in: [src/decode/webgpu/nodes/GainMapNode.ts:229](https://github.com/MONOGRID/gainmap-js/blob/b3cfd9f80e0f22d400d4b57707483ee0ac566757/src/decode/webgpu/nodes/GainMapNode.ts#L229)

Calls [GainMapNode.decode](../wiki/#decode) once per render, before the node is evaluated.

#### Parameters

##### frame

`NodeFrame`

#### Returns

`undefined`

#### Overrides

`RenderTargetNode.updateBefore`
