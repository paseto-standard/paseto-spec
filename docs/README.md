# Implementation Details

## Paseto Message Format:

### Without the Optional Footer

```
version.purpose.payload
```

### With the Optional Footer

```
version.purpose.payload.footer
```

The `version` identifies a fixed cryptographic suite. Defined values are `v1`,
`v2`, `v3`, `v4`, `v5`, and `v6`. Versions 1 and 2 are deprecated; see
[Protocol Versions](01-Protocol-Versions/README.md) for supported families and
default version policy.

PASETO serializes its payload as a JSON string. Future documents **MAY** specify using 
PASETO with non-JSON encoding. When this happens, a suffix will be appended to the version tag
when a non-JSON encoding rule is used.

> For example, a future PASETO-CBOR proposal might define its versions as `v1c`, `v2c`, `v3c`,
> and `v4c`. The underlying cryptography will be the same as `v1`, `v2`, `v3`, and `v4`
> respectively. Keys **SHOULD** be portable across different underlying encodings, but tokens
> **MUST NOT** be transmutable between encodings without access to the symmetric key (`local` tokens)
> or secret key (`public` tokens).

The `purpose` is a short string describing the purpose of the token. Accepted values:
`local`, `public`.

* `local`: shared-key authenticated encryption
* `public`: public-key digital signatures; **not encrypted**

Any optional data can be appended to the end. This information is NOT encrypted, but it is
used in calculating the authentication tag for the payload. It's always base64url-encoded.

 * For local tokens, it's included in the associated data alongside the nonce.
 * For public tokens, it's appended to the message during the actual
   authentication/signing step, in accordance to
   [our standard format](01-Protocol-Versions/Common.md#authentication-padding).

Thus, if you want unencrypted, but authenticated, tokens, you can simply set your payload
to an empty string, then your footer to the message you want to authenticate, and use a
local token.

Conversely, if you want to support key rotation, you can use the unencrypted footer to store
the Key-ID.

If you want public-key encryption, check out [PASERK](https://github.com/paseto-standard/paserk).

### Token Opacity

Implementations **MAY** support opaque tokens, which omit the serialized version and purpose
header and obtain it from the selected key's metadata instead. Opacity **MUST** be disabled by
default and **MUST NOT** be enabled unless the developer explicitly opts in and supplies a
keyring, even if that keyring contains only one key. Implementations **MUST** enforce
[Algorithm Lucidity](02-Implementation-Guide/03-Algorithm-Lucidity.md).

Opaque tokens **MUST** have a non-empty footer containing a key identifier that selects a key
from the configured keyring, so that key rotation does not depend on an omitted header.
Their serialized format is `payload.footer`, with both components encoded as in ordinary
PASETO tokens. Opacity **MAY** be used with either `local` or `public` tokens; omitting the
header does not encrypt a `public` token's payload or conceal metadata exposed by the footer.

In this situation, the following tokens are considered equivalent:

```json5
{
  "normal-paseto":
    "v4.local.8zCdZqdMg5FerLv1kiJDW6gs-uZtw7i66UdIaQG1aKAhgR4fINJggpNJFtXiG7d1y1b4fU_vPK4gILXCDT0oz2Gvy0YBRq0Et-zwOnFqtEH0pHoNdH8tplhH6ohMlW25Dvy-F_eCnMoQzkU.eyJraWQiOiIxIn0",
  "opaque-paseto":
    "8zCdZqdMg5FerLv1kiJDW6gs-uZtw7i66UdIaQG1aKAhgR4fINJggpNJFtXiG7d1y1b4fU_vPK4gILXCDT0oz2Gvy0YBRq0Et-zwOnFqtEH0pHoNdH8tplhH6ohMlW25Dvy-F_eCnMoQzkU.eyJraWQiOiIxIn0",
  // Encoded with PASERK:
  "symmetric-key":
    "k4.local.NX-ZLvLbx_nLVaHpnBogj6IY5ddiJxjOZNrJ_p_O0Zo",
}
```

In this example, footer `{"kid":"1"}` selects the key registered under `1` in the configured
keyring. That key supplies the header `v4.local.`. The header remains part of the authenticated
cryptographic input; only its serialization is omitted. The two representations are accepted
as equivalent only when opacity is enabled.

See [Opaque Token Processing](02-Implementation-Guide/01-Payload-Processing.md#opaque-token-processing)
for creation, parsing, and key-selection requirements.

### Implicit Assertions

PASETO `v3`, `v4`, `v5`, and `v6` tokens support a feature called **implicit assertions**, which
are used in the calculation of the MAC (`local` tokens) or digital signature (`public` tokens), but
**NOT** stored in the token. (Thus, its implicitness.)

An implicit assertion MUST be provided by the caller explicitly when validating a PASETO token
if it was provided at the time of creation.

## Versions and their Respective Purposes

See [Protocol Versions](01-Protocol-Versions) for specifics.

## What are Paseto's design goals?

### 1. Resistance to Implementation Error / Misuse

While it will be possible for motivated developers to discover novel ways to
make any tool insecure, Paseto attempts to make it easier to develop secure
implementations than to develop insecure implementations of the standard.

To accomplish this goal, we cast aside runtime protocol negotiation and
so-called "algorithm agility" in favor of pre-negotiated protocols with
version identifiers.

For `local` tokens, we encrypt them exclusively using authenticated encryption
with additional data (AEAD) modes.

### 2. Usability

Developers who are already familiar with JSON Web Tokens (JWT) should be able
to, intuitively, use Paseto in their software with minimal friction.

Additionally, developers who are not already familiar with JWT should be able
to pick up Paseto and use it successfully without introducing security flaws
into their application.

## Was "Stateless Session Tokens" one of Paseto's Design Goals?

No, neither Paseto nor JWT were designed for
[stateless session management](http://cryto.net/~joepie91/blog/2016/06/13/stop-using-jwt-for-sessions/),
which is largely an anti-pattern.

There is no built-in mechanism to defeat replay attacks within the validity
window, should a token become compromised, without server-side persistent
data storage.

Therefore, neither PASETO nor JWT should be used in any attempt to obviate the
need for server-side persistent data storage. 

### What Should We Use PASETO For?

Some example use-cases:

1. (`local`): Tamper-proof, short-lived immutable data stored on client machines.
   * e.g. "remember me on this computer" cookies, which secure a unique ID that
     are used in a database lookup upon successful validation to provide long-term
     user authentication across multiple browsing sessions.
2. (`public`): Transparent claims provided by a third party.
   * e.g. Authentication and authorization protocols (OAuth 2, OIDC).

## Does PASETO Guarantee the Order of Keys in Its Payload?

**No.** Consistently guaranteeing a given order to a deserialized JSON string is
nontrivial across programming languages. You should not rely on this ordering behavior
when using PASETO.

Although ordering is not guaranteed, the contents will be cryptographically verified,
and the thing that gets authenticated is a JSON string, not a deserialized object, so
this non-guarantee will not affect the security of the token.
