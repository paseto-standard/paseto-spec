# Paseto Version 5

## Token Parsing and Footer Handling

These requirements apply to version 5 tokens.

Ordinary tokens **MUST** contain exactly three components
(`v5.purpose.payload`) or four components (`v5.purpose.payload.footer`),
separated by periods. The payload component **MUST NOT** be empty. If a footer
component is present, it **MUST NOT** be empty. Reject extra components and
invalid Base64url encodings. The explicitly opted-in
[opaque format](../02-Implementation-Guide/01-Payload-Processing.md#opaque-token-processing)
uses `payload.footer` instead.

For Decrypt and Verify, `f` in the cryptographic steps means the actual decoded
footer bytes extracted from the token, or the empty byte string if absent.
Implementations **MUST** authenticate these actual bytes even when the caller
has not supplied an expected footer. They **MUST NOT** decode and re-encode
structured footer contents before authentication.

An API **MAY** additionally accept an expected value for the footer. If supplied,
including an explicitly empty expected footer, it **MUST** be compared with the
actual footer using a constant-time comparison, and a mismatch **MUST** cause
rejection. Omitting an expected footer means no application-level equality
constraint; it does not omit the token's footer from authentication.

Before slicing a decoded `local` payload into fields, implementations **MUST**
reject payloads shorter than 80 bytes (the nonce plus authentication tag).
The signature-length minimum for `public` tokens is specified in Verify below.

## GetNonce

Throw an exception. We don't do this in version 5.

## Encrypt

Given a message `m`, key `k`, and optional footer `f` (which defaults to empty
string), and an optional implicit assertion `i` (which defaults to empty string):

1. Before encrypting, first assert that the key being used is intended for use
   with `v5.local` tokens, and has a length of 256 bits (32 bytes).
   See [Algorithm Lucidity](../02-Implementation-Guide/03-Algorithm-Lucidity.md)
   for more information.
2. Set header `h` to `v5.local.`
   **Note**: This includes the trailing period.
3. Generate 32 random bytes from the OS's CSPRNG to get the nonce, `n`.
4. Split the key into an Encryption key (`Ek`) and Authentication key (`Ak`),
   using HKDF-HMAC-SHA384, with `n` appended to the info rather than the salt.
    * The output length **MUST** be 48 for both key derivations.
    * The derived key will be the leftmost 32 bytes of the first HKDF derivation for `Ek` 
    and the full 48 bytes for `Ak`.

   The remaining 16 bytes of the first key derivation (from which `Ek` is derived)
   will be used as a counter nonce (`n2`):
   ```
   tmp = hkdf_sha384(
       len = 48,
       ikm = k,
       info = "paseto-encryption-key" || n,
       salt = NULL
   );
   Ek = tmp[0:32]
   n2 = tmp[32:]
   Ak = hkdf_sha384(
       len = 48,
       ikm = k,
       info = "paseto-auth-key-for-aead" || n,
       salt = NULL
   );
   ```
5. Encrypt the message using `AES-256-CTR`, using `Ek` as the key and `n2` as the
   initial counter block, following
   [AES-256-CTR Counter Encoding](Common.md#aes-256-ctr-counter-encoding).
   We'll call the encrypted output of this step `c`:
   ```
   c = aes256ctr_encrypt(
       plaintext = m,
       nonce = n2
       key = Ek
   );
   ```
6. Pack `h`, `n`, `c`, `f`, and `i` together using
   [PAE](Common.md#authentication-padding)
   (pre-authentication encoding). We'll call this `preAuth`.
7. Calculate HMAC-SHA384 of the output of `preAuth`, using `Ak` as the
   authentication key. We'll call this `t`.
8. If `f` is:
    * Empty: return "`h` || base64url(`n` || `c` || `t`)"
    * Non-empty: return "`h` || base64url(`n` || `c` || `t`) || `.` || base64url(`f`)"
    * ...where || means "concatenate"
    * Note: `base64url()` means Base64url from RFC 4648 without `=` padding.

## Decrypt

Given a message `m`, key `k`, and optional expected footer
(which is omitted by default), and an optional
implicit assertion `i` (which defaults to empty string):

Footer extraction, expected-footer matching, token structure, and minimum
decoded payload lengths **MUST** follow
[Token Parsing and Footer Handling](#token-parsing-and-footer-handling).
In the steps below, `f` is the actual footer extracted from the token.

1. Before decrypting, first assert that the key being used is intended for use
   with `v5.local` tokens, and has a length of 256 bits (32 bytes).
   See [Algorithm Lucidity](../02-Implementation-Guide/03-Algorithm-Lucidity.md)
   for more information.

   Implementations **MUST** bind the algorithm selection to the key, not the header.
2. Extract the actual footer `f` from the token and, if the caller supplied an
   expected footer, require a constant-time match as specified above.
    * If `f` is allowed to be a JSON-encoded blob, implementations **SHOULD** allow
      users to provide guardrails against invalid JSON tokens.
      See [this document](../02-Implementation-Guide/01-Payload-Processing.md#optional-footer)
      for specific guidance and example code.
3. Verify that the message begins with `v5.local.`, otherwise throw an
   exception. This constant will be referred to as `h`.
    * **Note**: This includes the trailing period.
    * **Future-proofing**: If a future PASETO variant allows for encodings other
      than JSON (e.g., CBOR), future implementations **MAY** also permit those
      values at this step (e.g. `v5c.local.`).
4. Decode the payload (`m` sans `h`, `f`, and the optional trailing period
   between `m` and `f`) from base64url to raw binary. Set:
    * `n` to the leftmost 32 bytes
    * `t` to the rightmost 48 bytes
    * `c` to the middle remainder of the payload, excluding `n` and `t`
5. Split the key (`k`) into an Encryption key (`Ek`) and an Authentication key
   (`Ak`), `n` appended to the HKDF info.
    * For encryption keys, the **info** parameter for HKDF **MUST** be set to
      **paseto-encryption-key**.
    * For authentication keys, the **info** parameter for HKDF **MUST** be set to
      **paseto-auth-key-for-aead**.
    * The output length **MUST** be 48 for both key derivations.
      The leftmost 32 bytes of the first key derivation will produce `Ek`, while
      the remaining 16 bytes will be the AES nonce `n2`.

   ```
   tmp = hkdf_sha384(
       len = 48,
       ikm = k,
       info = "paseto-encryption-key" || n,
       salt = NULL
   );
   Ek = tmp[0:32]
   n2 = tmp[32:]
   Ak = hkdf_sha384(
       len = 48,
       ikm = k,
       info = "paseto-auth-key-for-aead" || n,
       salt = NULL
   );
   ```
6. Pack `h`, `n`, `c`, `f`, and `i` together (in that order) using
   [PAE](Common.md#authentication-padding).
   We'll call this `preAuth`.
7. Recalculate HMAC-SHA-384 of `preAuth` using `Ak` as the key. We'll call this `t2`.
8. Compare `t` with `t2` using a constant-time string compare function. If they
   are not identical, throw an exception.
    * You **MUST** use a constant-time string compare function to be compliant.
      If you do not have one available to you in your programming language/framework,
      you MUST use [Double HMAC](https://paragonie.com/blog/2015/11/preventing-timing-attacks-on-string-comparison-with-double-hmac-strategy).
    * Common utilities that were not intended for cryptographic comparisons, such as
      Java's `Array.equals()` or PHP's `==` operator, are explicitly forbidden.
9. Decrypt `c` using `AES-256-CTR`, using `Ek` as the key and `n2` as the
   initial counter block, following
   [AES-256-CTR Counter Encoding](Common.md#aes-256-ctr-counter-encoding),
   then return the plaintext.
   ```
   return aes256ctr_decrypt(
       cipherext = c,
       nonce = n2
       key = Ek
   );
   ```

## Sign

Given a message `m`, 32-byte ML-DSA-87 seed `sk` (which will be expanded into a
full 4896-byte secret key at runtime), an optional footer `f` (which defaults to empty
string), and an optional implicit assertion `i` (which defaults to empty 
string):

1. Before signing, first assert that the key being used is intended for use
   with `v5.public` tokens, and is the secret key of the intended keypair.
   See [Algorithm Lucidity](../02-Implementation-Guide/03-Algorithm-Lucidity.md)
   for more information.
2. Set `h` to `v5.public.`  
   **Note**: This includes the trailing period.
3. Pack `pk`, `h`, `m`, `f`, and `i` together using
   [PAE](Common.md#authentication-padding)
   (pre-authentication encoding). We'll call this `m2`.
    * Note: `pk` is the public key corresponding to `sk`. `pk` **MUST** be
      2592 bytes long.
4. Sign `m2` using ML-DSA-87 with the keypair derived from seed `sk` using
   ML-DSA.KeyGen_internal from [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final).
   Use the pure ML-DSA.Sign algorithm with an empty context string (not HashML-DSA).
   Both hedged and deterministic signing as specified in FIPS 204 are permitted.
   We'll call the signature `sig`. The output of `sig` **MUST** be 4627 bytes long.
   
   ```
   sig = mldsa87_sign(
       message = m2,
       secret_key_seed = sk,
       context = ""
   );
   ```
5. If `f` is:
    * Empty: return "`h` || base64url(`m` || `sig`)"
    * Non-empty: return "`h` || base64url(`m` || `sig`) || `.` || base64url(`f`)"
    * ...where || means "concatenate"
    * Note: `base64url()` means Base64url from RFC 4648 without `=` padding.

## Verify

Given a signed message `sm`, ML-DSA-87 public key `pk` (which is 2592 bytes 
long), and optional expected footer (which is omitted by default), and an
optional implicit assertion `i` (which defaults to empty string):

Footer extraction, expected-footer matching, token structure, and minimum
decoded payload lengths **MUST** follow
[Token Parsing and Footer Handling](#token-parsing-and-footer-handling).
In the steps below, `f` is the actual footer extracted from the token.

1. Before verifying, first assert that the key being used is intended for use
   with `v5.public` tokens, and is the public key of the intended keypair.
   See [Algorithm Lucidity](../02-Implementation-Guide/03-Algorithm-Lucidity.md)
   for more information.
   
   Implementations **MUST** bind the algorithm selection to the key, not the header.
2. Extract the actual footer `f` from the token and, if the caller supplied an
   expected footer, require a constant-time match as specified above.
3. Verify that the message begins with `v5.public.`, otherwise throw an
   exception. This constant will be referred to as `h`.  
   **Note**: This includes the trailing period.
4. Decode the payload (`sm` sans `h`, `f`, and the optional trailing period
   between `m` and `f`) from base64url to raw binary. If the decoded payload is
   shorter than 4627 bytes, throw an exception. Set:
    * `s` to the rightmost 4627 bytes
    * `m` to the leftmost remainder of the payload, excluding `s`
5. Pack `pk`, `h`, `m`, `f`, and `i` together (in that order) using PAE (see
   [PAE](Common.md#authentication-padding)).
   We'll call this `m2`.
    * `pk` **MUST** be 2592 bytes long.
6. Use pure ML-DSA-87 (ML-DSA.Verify from FIPS 204) with an empty context
   string to verify that the signature is valid for the message:
   ```
   valid = mldsa87_verify(
       signature = s,
       message = m2,
       public_key = pk,
       context = ""
   );
   ```
7. If the signature is valid, return `m`. Otherwise, throw an exception.
