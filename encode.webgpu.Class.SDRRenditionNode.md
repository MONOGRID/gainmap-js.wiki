[@monogrid/gainmap-js](../wiki/modules) / [encode/webgpu](../wiki/encode.webgpu) / SDRRenditionNode

# Class: SDRRenditionNode

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:88](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L88)

A TSL texture node holding the SDR rendition of an HDR image: the first step of gain map encoding.

The HDR input is exposed, tone mapped (with the three.js TSL tone mapping functions)
and adjusted (brightness, contrast, saturation) into an 8 bit sRGB render target.

It renders only when something changed (input, tone mapping or any uniform value):
sampling the node costs a single texture read, like any other texture.

## Example

```ts
import { SDRRenditionNode } from '@monogrid/gainmap-js/encode/webgpu'
import { AgXToneMapping, LinearToneMapping } from 'three/webgpu'

const sdr = new SDRRenditionNode(hdrTexture, { toneMapping: AgXToneMapping })
material.colorNode = sdr
sdr.exposure.value = 0.8 // renders again once, on the next frame
sdr.setToneMapping(LinearToneMapping)
```

## Extends

- [`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)

## Constructors

### Constructor

> **new SDRRenditionNode**(`hdr`, `options?`): `SDRRenditionNode`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:112](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L112)

#### Parameters

##### hdr

[`HDRInput`](../wiki/encode.webgpu.TypeAlias.HDRInput)

HDR input, a texture or a TSL node returning a linear HDR color

##### options?

[`SDRRenditionNodeOptions`](../wiki/encode.webgpu.TypeAlias.SDRRenditionNodeOptions) = `{}`

#### Returns

`SDRRenditionNode`

#### Throws

if the input is a generic node and `width` or `height` are not provided

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`constructor`](../wiki/decode.webgpu.Class.RenderTargetNode#constructor)

## Properties

### \_material

> `protected` **\_material**: `NodeMaterial`

Defined in: [src/core/webgpu/RenderTargetNode.ts:42](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L42)

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_material`](../wiki/decode.webgpu.Class.RenderTargetNode#_material)

***

### \_quadMesh

> `protected` **\_quadMesh**: `QuadMesh`

Defined in: [src/core/webgpu/RenderTargetNode.ts:41](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L41)

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_quadMesh`](../wiki/decode.webgpu.Class.RenderTargetNode#_quadmesh)

***

### hdr

> `readonly` **hdr**: `Node`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:94](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L94)

The HDR input, as a node

***

### renderTarget

> `readonly` **renderTarget**: `RenderTarget`

Defined in: [src/core/webgpu/RenderTargetNode.ts:33](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L33)

The render target holding the result

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`renderTarget`](../wiki/decode.webgpu.Class.RenderTargetNode#rendertarget)

***

### revision

> **revision**: `number` = `0`

Defined in: [src/core/webgpu/RenderTargetNode.ts:39](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L39)

Incremented every time the render target is rendered,
nodes depending on this one use it to know when to render again

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`revision`](../wiki/decode.webgpu.Class.RenderTargetNode#revision)

***

### uniforms

> `readonly` **uniforms**: [`SDRRenditionNodeUniforms`](../wiki/encode.webgpu.TypeAlias.SDRRenditionNodeUniforms)

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:99](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L99)

Shared uniforms

## Accessors

### brightness

#### Get Signature

> **get** **brightness**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:146](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L146)

Brightness offset applied after tone mapping

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### contrast

#### Get Signature

> **get** **contrast**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:148](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L148)

Contrast applied after tone mapping

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### exposure

#### Get Signature

> **get** **exposure**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:144](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L144)

Exposure applied to the HDR input before tone mapping

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:179](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L179)

Height of the output, 0 while the input texture is not loaded

##### Returns

`number`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`height`](../wiki/decode.webgpu.Class.RenderTargetNode#height)

***

### saturation

#### Get Signature

> **get** **saturation**(): `UniformNode`\<`"float"`, `number`\>

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:150](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L150)

Saturation applied after tone mapping

##### Returns

`UniformNode`\<`"float"`, `number`\>

***

### value

#### Get Signature

> **get** **value**(): `Texture`

Defined in: [src/core/webgpu/RenderTargetNode.ts:139](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L139)

##### Returns

`Texture`

#### Set Signature

> **set** **value**(`value`): `void`

Defined in: [src/core/webgpu/RenderTargetNode.ts:133](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L133)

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

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:172](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L172)

Width of the output, 0 while the input texture is not loaded

##### Returns

`number`

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`width`](../wiki/decode.webgpu.Class.RenderTargetNode#width)

***

### type

#### Get Signature

> **get** `static` **type**(): `string`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:89](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L89)

##### Returns

`string`

## Methods

### \_getDependencies()

> `protected` **\_getDependencies**(): [`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)[]

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:233](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L233)

Render target nodes read by this node, rendered (if needed) before this one

#### Returns

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode)[]

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_getDependencies`](../wiki/decode.webgpu.Class.RenderTargetNode#_getdependencies)

***

### \_getState()

> `protected` **\_getState**(): (`number` \| `undefined`)[]

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:225](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L225)

Values the result depends on, compared with `===` to the ones of the last render

#### Returns

(`number` \| `undefined`)[]

#### Overrides

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_getState`](../wiki/decode.webgpu.Class.RenderTargetNode#_getstate)

***

### \_onRender()

> `protected` **\_onRender**(): `void`

Defined in: [src/core/webgpu/RenderTargetNode.ts:81](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L81)

Called after the render target has been rendered

#### Returns

`void`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`_onRender`](../wiki/decode.webgpu.Class.RenderTargetNode#_onrender)

***

### clone()

> **clone**(): `SDRRenditionNode`

Defined in: [src/core/webgpu/RenderTargetNode.ts:147](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L147)

Clones created by `sample()` & co. are plain TextureNodes reading this node's texture,
they keep it updated before rendering as well

#### Returns

`SDRRenditionNode`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`clone`](../wiki/decode.webgpu.Class.RenderTargetNode#clone)

***

### dispose()

> **dispose**(): `void`

Defined in: [src/core/webgpu/RenderTargetNode.ts:158](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L158)

Disposes the render target and the material

#### Returns

`void`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`dispose`](../wiki/decode.webgpu.Class.RenderTargetNode#dispose)

***

### getToneMapping()

> **getToneMapping**(): `ToneMapping`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:155](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L155)

The tone mapping applied to the SDR rendition

#### Returns

`ToneMapping`

***

### invalidate()

> **invalidate**(): `SDRRenditionNode`

Defined in: [src/core/webgpu/RenderTargetNode.ts:87](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L87)

Forces a render the next time [RenderTargetNode.render](../wiki/decode.webgpu.Class.RenderTargetNode#render) is called,
use it when something the node can't track changed (e.g. a custom input node)

#### Returns

`SDRRenditionNode`

#### Inherited from

[`RenderTargetNode`](../wiki/decode.webgpu.Class.RenderTargetNode).[`invalidate`](../wiki/decode.webgpu.Class.RenderTargetNode#invalidate)

***

### render()

> **render**(`renderer`): `boolean`

Defined in: [src/core/webgpu/RenderTargetNode.ts:100](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/core/webgpu/RenderTargetNode.ts#L100)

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

### setToneMapping()

> **setToneMapping**(`value`): `SDRRenditionNode`

Defined in: [src/encode/webgpu/nodes/SDRRenditionNode.ts:164](https://github.com/MONOGRID/gainmap-js/blob/dcc4e3a28248e649c4d342c9167640e681ee5586/src/encode/webgpu/nodes/SDRRenditionNode.ts#L164)

Sets the tone mapping applied to the SDR rendition
(`toneMapping` can't be used as a property name: it's a TSL method of every node)

#### Parameters

##### value

`ToneMapping`

any three.js tone mapping, e.g. `ACESFilmicToneMapping`, `AgXToneMapping`, `NeutralToneMapping`
or `LinearToneMapping` (which keeps the SDR rendition closest to the HDR input)

#### Returns

`SDRRenditionNode`
