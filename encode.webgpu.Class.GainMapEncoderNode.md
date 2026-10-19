[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / GainMapEncoderNode

# Class: GainMapEncoderNode

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:54](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L54)

A TSL texture node holding the gain map (recovery map) of an HDR image: the second step of gain map encoding.

The gain map is computed from the HDR input of a [SDRRenditionNode](../wiki/encode.webgpu.Class.SDRRenditionNode) and its SDR rendition,
into an 8 bit linear render target. The result is identical to the one of the WebGL `GainMapEncoderMaterial`.

It renders only when something changed (the SDR rendition or any uniform value),
the SDR rendition is rendered first when needed.

## Example

```ts
import { GainMapEncoderNode, SDRRenditionNode } from '@monogrid/gainmap-js/encode/webgpu'

const sdr = new SDRRenditionNode(hdrTexture)
const gainMap = new GainMapEncoderNode(sdr, { maxContentBoost: 8 })

material.colorNode = gainMap
gainMap.gamma.value.setScalar(1.2) // renders again once, on the next frame
const metadata = gainMap.metadata
```

## Extends

- [`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)

## Constructors

### Constructor

> **new GainMapEncoderNode**(`sdr`, `params?`): `GainMapEncoderNode`

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:73](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L73)

#### Parameters

##### sdr

[`SDRRenditionNode`](../wiki/encode.webgpu.Class.SDRRenditionNode)

the SDR rendition, its HDR input is the HDR input of the gain map

##### params?

`Partial`\<[`GainmapEncodingParameters`](../wiki/encode.TypeAlias.GainmapEncodingParameters)\> = `{}`

encoding parameters, all of them can be changed later through the uniforms

#### Returns

`GainMapEncoderNode`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`constructor`](../wiki/decode.webgpu.Class.RenderTargetNode#constructor)

## Properties

### \_material

> `protected` **\_material**: `NodeMaterial`

Defined in: [src/core/webgpu/RenderTargetNode.ts:42](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L42)

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_material`](../wiki/decode.webgpu.Class.RenderTargetNode#_material)

***

### \_quadMesh

> `protected` **\_quadMesh**: `QuadMesh`

Defined in: [src/core/webgpu/RenderTargetNode.ts:41](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L41)

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_quadMesh`](../wiki/decode.webgpu.Class.RenderTargetNode#_quadmesh)

***

### renderTarget

> `readonly` **renderTarget**: `RenderTarget`

Defined in: [src/core/webgpu/RenderTargetNode.ts:33](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L33)

The render target holding the result

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`renderTarget`](../wiki/decode.webgpu.Class.RenderTargetNode#rendertarget)

***

### revision

> **revision**: `number` = `0`

Defined in: [src/core/webgpu/RenderTargetNode.ts:39](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L39)

Incremented every time the render target is rendered,
nodes depending on this one use it to know when to render again

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`revision`](../wiki/decode.webgpu.Class.RenderTargetNode#revision)

***

### sdr

> `readonly` **sdr**: [`SDRRenditionNode`](../wiki/encode.webgpu.Class.SDRRenditionNode)

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:60](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L60)

The SDR rendition this gain map is computed from

***

### uniforms

> `readonly` **uniforms**: [`GainMapEncoderNodeUniforms`](../wiki/encode.webgpu.TypeAlias.GainMapEncoderNodeUniforms)

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:65](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L65)

Shared uniforms

## Accessors

### gamma

#### Get Signature

> **get** **gamma**(): `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:110](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L110)

##### See

[GainmapEncodingParameters.gamma](../wiki/encode.TypeAlias.GainmapEncodingParameters#gamma)

##### Returns

`UniformNode`\<`"vec3"`, `Vector3`\>

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:129](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L129)

Same size as the SDR rendition

##### Returns

`number`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`height`](../wiki/decode.webgpu.Class.RenderTargetNode#height)

***

### maxContentBoost

#### Get Signature

> **get** **maxContentBoost**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:124](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L124)

##### See

[GainmapEncodingParameters.maxContentBoost](../wiki/encode.TypeAlias.GainmapEncodingParameters#maxcontentboost)

##### Remarks

Non logarithmic space, values <= 1 are clamped to 1.0001 since a gain map can't encode an empty boost range

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### metadata

#### Get Signature

> **get** **metadata**(): [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:139](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L139)

The gain map metadata matching the current uniform values

##### Returns

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

***

### minContentBoost

#### Get Signature

> **get** **minContentBoost**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:119](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L119)

##### See

[GainmapEncodingParameters.minContentBoost](../wiki/encode.TypeAlias.GainmapEncodingParameters#mincontentboost)

##### Remarks

Non logarithmic space

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### offsetHdr

#### Get Signature

> **get** **offsetHdr**(): `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:114](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L114)

##### See

[GainmapEncodingParameters.offsetHdr](../wiki/encode.TypeAlias.GainmapEncodingParameters#offsethdr)

##### Returns

`UniformNode`\<`"vec3"`, `Vector3`\>

***

### offsetSdr

#### Get Signature

> **get** **offsetSdr**(): `UniformNode`\<`"vec3"`, `Vector3`\>

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:112](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L112)

##### See

[GainmapEncodingParameters.offsetSdr](../wiki/encode.TypeAlias.GainmapEncodingParameters#offsetsdr)

##### Returns

`UniformNode`\<`"vec3"`, `Vector3`\>

***

### value

#### Get Signature

> **get** **value**(): `Texture`

Defined in: [src/core/webgpu/RenderTargetNode.ts:139](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L139)

##### Returns

`Texture`

#### Set Signature

> **set** **value**(`value`): `void`

Defined in: [src/core/webgpu/RenderTargetNode.ts:133](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L133)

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

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:127](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L127)

Same size as the SDR rendition

##### Returns

`number`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`width`](../wiki/decode.webgpu.Class.RenderTargetNode#width)

***

### type

#### Get Signature

> **get** `static` **type**(): `string`

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:55](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L55)

##### Returns

`string`

## Methods

### \_getDependencies()

> `protected` **\_getDependencies**(): [`SDRRenditionNode`](../wiki/encode.webgpu.Class.SDRRenditionNode)[]

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:162](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L162)

Render target nodes read by this node, rendered (if needed) before this one

#### Returns

[`SDRRenditionNode`](../wiki/encode.webgpu.Class.SDRRenditionNode)[]

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_getDependencies`](../wiki/decode.webgpu.Class.RenderTargetNode#_getdependencies)

***

### \_getState()

> `protected` **\_getState**(): `number`[]

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:154](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L154)

Values the result depends on, compared with `===` to the ones of the last render

#### Returns

`number`[]

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_getState`](../wiki/decode.webgpu.Class.RenderTargetNode#_getstate)

***

### \_onRender()

> `protected` **\_onRender**(): `void`

Defined in: [src/encode/webgpu/nodes/GainMapEncoderNode.ts:166](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/encode/webgpu/nodes/GainMapEncoderNode.ts#L166)

Called after the render target has been rendered

#### Returns

`void`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_onRender`](../wiki/decode.webgpu.Class.RenderTargetNode#_onrender)

***

### clone()

> **clone**(): `GainMapEncoderNode`

Defined in: [src/core/webgpu/RenderTargetNode.ts:147](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L147)

Clones created by `sample()` & co. are plain TextureNodes reading this node's texture,
they keep it updated before rendering as well

#### Returns

`GainMapEncoderNode`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`clone`](../wiki/decode.webgpu.Class.RenderTargetNode#clone)

***

### dispose()

> **dispose**(): `void`

Defined in: [src/core/webgpu/RenderTargetNode.ts:158](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L158)

Disposes the render target and the material

#### Returns

`void`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`dispose`](../wiki/decode.webgpu.Class.RenderTargetNode#dispose)

***

### invalidate()

> **invalidate**(): `GainMapEncoderNode`

Defined in: [src/core/webgpu/RenderTargetNode.ts:87](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L87)

Forces a render the next time [RenderTargetNode.render](../wiki/decode.webgpu.Class.RenderTargetNode#render) is called,
use it when something the node can't track changed (e.g. a custom input node)

#### Returns

`GainMapEncoderNode`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`invalidate`](../wiki/decode.webgpu.Class.RenderTargetNode#invalidate)

***

### render()

> **render**(`renderer`): `boolean`

Defined in: [src/core/webgpu/RenderTargetNode.ts:100](https://github.com/MONOGRID/gainmap-js/blob/66c63ae72a13114a358a841134621727efc4027e/src/core/webgpu/RenderTargetNode.ts#L100)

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
