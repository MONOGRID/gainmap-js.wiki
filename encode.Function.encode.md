[@monogrid/gainmap-js](../wiki/modules) / [encode](../wiki/encode) / encode

# Function: encode()

> **encode**(`params`): `object`

Encodes a Gainmap starting from an HDR file.

## Parameters

• **params**: [`EncodingParametersBase`](../wiki/encode.TypeAlias.EncodingParametersBase)

Encoding Parameters

## Returns

`object`

### gainMap

> **gainMap**: [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1009`, [`GainMapEncoderMaterial`](../wiki/encode.Class.GainMapEncoderMaterial)\> = `gainMapRenderer`

### getMetadata()

> **getMetadata**: () => [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

#### Returns

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata)

### hdr

> **hdr**: `DataTexture` = `dataTexture`

### sdr

> **sdr**: [`QuadRenderer`](../wiki/core.Class.QuadRenderer)\<`1009`, [`SDRMaterial`](../wiki/encode.Class.SDRMaterial)\>

## Remarks

if you do not pass a `renderer` parameter
you must manually dispose the result
```js
const encodingResult = await encode({ ... })
// do something with the buffers
const sdr = encodingResult.sdr.getArray()
const gainMap = encodingResult.gainMap.getArray()
// after that
encodingResult.sdr.dispose()
encodingResult.gainMap.dispose()
```

## Example

```ts
import { encode, findTextureMinMax } from '@monogrid/gainmap-js'
import { EXRLoader } from 'three/examples/jsm/loaders/EXRLoader.js'

// load an HDR file
const loader = new EXRLoader()
const image = await loader.loadAsync('image.exr')

// find RAW RGB Max value of a texture
const textureMax = await findTextureMinMax(image)

// Encode the gainmap
const encodingResult = encode({
  image,
  // this will encode the full HDR range
  maxContentBoost: Math.max.apply(this, textureMax)
})
// can be re-encoded after changing parameters
encodingResult.sdr.material.exposure = 0.9
encodingResult.sdr.render()
// or
encodingResult.gainMap.material.gamma = [1.1, 1.1, 1.1]
encodingResult.gainMap.render()

// do something with encodingResult.gainMap.toArray()
// and encodingResult.sdr.toArray()

// renderers must be manually disposed
encodingResult.sdr.dispose()
encodingResult.gainMap.dispose()
```

## Defined in

[src/encode/encode.ts:60](https://github.com/MONOGRID/gainmap-js/blob/c73fd7a5070af36b0303395c81b8566d620620ee/src/encode/encode.ts#L60)
