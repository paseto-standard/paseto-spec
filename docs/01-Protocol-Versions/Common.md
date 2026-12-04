# Common Implementation Details

## Base64 Encoding

Nearly every component in a Paseto (except for the version, purpose, and the `.`
separators) will be encoded using [Base64url](https://tools.ietf.org/html/rfc4648#page-8),
without `=` padding.

This is implemented in our [constant-time RFC 4648 library](https://github.com/paragonie/constant_time_encoding)
as `Base64UrlSafe::encodeUnpadded()`.

### Base64 Decoding

When decoding a base64url-encoded segment of a PASETO token, implementations
**MUST** be strict about the padding:

* Padding with `=` characters is *forbidden*.
* If there are trailing bits (2 or 4) due to the length of the segment, all trailing 
  **MUST** be cleared, or the message is rejected.

## AES-256-CTR Counter Encoding

> [!NOTE]
> This is only relevant for [v1.local](Version1.md), [v3.local](Version3.md), and
> [v5.local](Version5.md).

The 16-byte nonce for AES-256-CTR specified by the protocol **MUST** be used 
unchanged as the initial counter block. This is `n[16:]` in version 1 and `n2`
in versions 3 and 5.

The first keystream block **MUST** be the AES-256 encryption of this initial
counter block under `Ek`, without first incrementing the counter. For each
subsequent block, implementations **MUST** increment the entire counter as an
unsigned 128-bit big-endian integer, modulo 2^128. The rightmost byte is the
least significant byte, and carries propagate toward the leftmost byte.
Implementations **MUST NOT** reverse the nonce bytes, reset any portion of the
initial counter, or limit carry propagation to a smaller counter field.
Encryption and decryption **MUST** use the same counter sequence.

For example, these initial counter blocks produce the following next blocks
(all values are hexadecimal):

| Initial counter block              | Next counter block                 |
| ---------------------------------- | ---------------------------------- |
| `000000000000000000000000000000ff` | `00000000000000000000000000000100` |
| `000000000000000000000000ffffffff` | `00000000000000000000000100000000` |
| `ffffffffffffffffffffffffffffffff` | `00000000000000000000000000000000` |

This counter encoding applies only to AES-256-CTR.

## Authentication Padding

Multi-part messages (e.g. header, content, footer) are encoded
in a specific manner before being passed to the respective
cryptographic function.

In `local` mode, this encoding is applied to the additional
associated data (AAD). In `remote` mode, which is not encrypted,
this encoding is applied to the components of the token, with
respect to the protocol version being followed.

The reference implementation resides in `Util::preAuthEncode()`.
We will refer to it as **PAE** in this document (short for
Pre-Authentication Encoding).

### PAE Definition

**PAE()** accepts an array of strings (usually denoted as
`array<int, string>` in docblocks to signify integer keys, but in
other languages, `string[]` is preferred; in the PHP community
they're synonymous).

**LE64()** encodes a 64-bit unsigned integer into a little-endian
binary string. The most significant bit MUST be cleared for interoperability
with programming languages that do not have unsigned integer support.

The first 8 bytes of the output will be the number of pieces. Typically
this is a small number (3 or 4). This is calculated by `LE64()` of the
size of the array.

Next, for each piece provided, the length of the piece is encoded via
`LE64()` and prefixed to each piece before concatenation.

An implementation may look like this:

```javascript
function LE64(n) {
    var str = '';
    for (var i = 0; i < 8; ++i) {
        if (i === 7) {
            // Clear the MSB for interoperability
            n &= 127;
        }
        str += String.fromCharCode(n & 255);
        n = n >>> 8;
    }
    return str;
}
function PAE(pieces) {
    if (!Array.isArray(pieces)) {
        throw TypeError('Expected an array.');
    }
    var count = pieces.length;
    var output = LE64(count);
    for (var i = 0; i < count; i++) {
        output += LE64(pieces[i].length);
        output += pieces[i];
    }
    return output;
}
```

As a consequence:

* `PAE([])` will always return `"\x00\x00\x00\x00\x00\x00\x00\x00"`
* `PAE([''])` will always return 
  `"\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00"`
* `PAE(['test'])` will always return 
  `"\x01\x00\x00\x00\x00\x00\x00\x00\x04\x00\x00\x00\x00\x00\x00\x00test"`
* `PAE('test')` will throw a `TypeError`

As a result, you cannot create a collision with only a partially controlled
plaintext. Either the number of pieces will differ, or the length of one
of the fields (which is prefixed to the input you can provide) will differ,
or both.

Due to the length being expressed as an unsigned 64-bit integer, it remains
infeasible to generate/transmit enough data to create an integer overflow. 

This is not used to encode data prior to decryption, and no decoding function
is provided or specified. This merely exists to prevent canonicalization
attacks.
