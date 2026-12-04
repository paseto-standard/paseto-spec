# Rationale for V5/V6

This document aims to capture the rationale for specifying new modes
(v5 to succeed v3, v6 to succeed v4) for PASETO.

## Primary Motivations for New Versions

The primary motivation for Version 5 and Version 6 is the threat of 
Cryptography-Relevant Quantum Computers (CRQCs), which can break the Elliptic
Curve Discrete Logarithm Problem, which completely breaks the security of RSA,
ECDSA, and EdDSA.

Therefore, we propose new PASETO versions for Post-Quantum Cryptography.

### v5.public

For v5.public, we opt for ML-DSA-87 (one of the [FIPS-204](https://csrc.nist.gov/pubs/fips/204/final)
parameter sets). This provides the most compact signature that targets the 256-bit
security level, and is compatible with [CNSA 2.0's parameter recommendations](https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF).

>  Use Level V parameters for all classification levels.

The main reason for this parameter selection is to choose a compact FIPS-compatible
signature algorithm that achieves post-quantum security. We choose ML-DSA because
it has an excellent security margin.

### v6.public

For v6.public, we opt for ML-DSA-44, the parameter set with the smallest signatures available 
in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) (2420 bytes).

ML-DSA-44 targets NIST security category 2, while v5.public's ML-DSA-87 targets NIST security
category 5. Version 6 signatures are bandwidth-efficient; version 5 is CNSA 2.0 compatible.

### v5.local / v6.local

No specific changes were needed from (v3.local, v4.local) respectively.
