[@monogrid/gainmap-js](../wiki/modules) / [decode](../wiki/decode) / extractISO

# Function: extractISO()

> **extractISO**(`input`): [`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata) \| `undefined`

Defined in: [src/decode/shared/utils/extractISO.ts:19](https://github.com/MONOGRID/gainmap-js/blob/29b7759ec39cc1b1a00e992f858614005bc73ee0/src/decode/shared/utils/extractISO.ts#L19)

Extracts ISO 21496-1 gain map metadata from a JPEG file

Looks for APP2 segments carrying the ISO 21496-1 namespace, skipping
the version-only segment stored in the primary image.

`0xFF 0xE2` cannot appear inside entropy-coded data, so a byte scan is safe.

## Parameters

### input

`Uint8Array`

an `Uint8Array` containing an encoded JPEG file

## Returns

[`GainMapMetadata`](../wiki/core.TypeAlias.GainMapMetadata) \| `undefined`

the parsed metadata or `undefined` if no supported ISO 21496-1 metadata is found
