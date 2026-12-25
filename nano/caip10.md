---
namespace-identifier: nano-caip10
title: Nano Namespace - Addresses
author: dhyabi2 (@dhyabi2)
discussions-to: https://github.com/ChainAgnostic/namespaces/pull/244
status: Draft
type: Standard
created: 2026-12-22
requires: ["CAIP-2", "CAIP-10"]
---

# CAIP-10

*For context, see the [CAIP-10][] specification.*

## Rationale

Nano accounts are Ed25519 public keys (with BLAKE2b-512 as the hash inside Ed25519).
Natively they are written as `nano_` followed by 60 characters: the 256-bit public key, padded with 4 zero bits at the front, and a 40-bit checksum, all in a Base32 alphabet that leaves out `0`, `2`, `l` and `v`.
Older software writes the same account with the legacy prefix `xrb_`.

[CAIP-10][] does not allow `_` inside `account_address`, so this profile uses the 60 characters after the prefix.
The prefix carries no network information: one public key is the same account string on every Nano network, so the CAIP-2 part alone identifies the network.

## Specification

A Nano CAIP-10 account identifier MUST follow:

```text
nano:<reference>:<account_body>
```

Where:

- `nano` is the namespace
- `<reference>` is defined by the [Nano CAIP-2 Profile][]
- `<account_body>` is the 60 characters that follow `nano_` (or `xrb_`) in a valid native Nano account

### Address Format

The account body MUST match:

```regex
^[13][13456789abcdefghijkmnopqrstuwxyz]{59}$
```

The first character is `1` or `3` because the 4 padding bits at the front are zero.
A regular-expression match is necessary but not sufficient: the checksum must also be valid.

### Resolution

To validate a Nano CAIP-10 identifier:

1. Validate the CAIP-2 reference according to the [Nano CAIP-2 Profile][].
2. Decode the 60 Base32 characters into 300 bits: 4 zero padding bits, the 256-bit public key, then a 40-bit checksum.
3. Compute BLAKE2b with a 5-byte digest over the 32-byte public key and reverse the byte order of the result.
4. Accept the account only if this equals the decoded checksum.

To display or use the account natively, prepend `nano_` to the account body.
Account validity does not depend on whether the account has been opened (has a block) on the network.

### Canonicalization

The account body is lower case, and the native form to restore is `nano_` (not the legacy `xrb_`).
Implementations that compare, deduplicate or store CAIP-10 identifiers SHOULD remove either native prefix and compare the remaining 60 characters, which encode the same public key in both cases.

### Backwards Compatibility

Accounts written with the legacy `xrb_` prefix map to the same CAIP-10 identifier as their `nano_` form.

## Security Considerations

A regular-expression match alone does not establish that an account is valid.
Implementations MUST verify the checksum before accepting an account, because a single mistyped character still matches the pattern.

The account string does not bind to a network.
Applications MUST take the network from the CAIP-2 reference and MUST NOT infer it from the account.

A valid identifier says nothing about who controls the key or whether the account holds a balance.

## Test Cases

Valid:

```text
# Genesis account on the main network
nano:mainnet:3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3

# Burn account (public key of all zeros) on the main network
nano:mainnet:1111111111111111111111111111111111111111111111111111hifc8npp

# Genesis account of the public beta network
nano:betanet:1betag7az9wk6rbis38s1d35hdsycz1bi95xg4g4j148p6afjk7embcurda4

# Default genesis account of the test network
nano:testnet:1jg8zygjg3pp5w644emqcbmjqpnzmubfni3kfe1s8pooeuxsw49fdq1mco9j
```

Invalid:

```text
# Native prefix retained inside account_address
nano:mainnet:nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3

# Last character changed: the pattern matches but the checksum does not
nano:mainnet:3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr1

# Upper case is not the canonical form
nano:mainnet:3T6K35GI95XU6TERGT6P69CK76OGMITSA8MNIJTPXM9FKCM736XTONCUOHR3

# Unregistered CAIP-2 reference
nano:dev:3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3

# Internal node network name instead of the registered reference
nano:live:3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3
```

## References

- [Nano Accounts][] - The `nano_` account format and its Base32 alphabet
- [Signing, Hashing and Key Derivation][] - Ed25519 with BLAKE2b and the account checksum
- [Account Encoding Implementation][] - Reference encoder and decoder in nano-node

[CAIP-10]: https://chainagnostic.org/CAIPs/caip-10
[Nano CAIP-2 Profile]: ./caip2.md
[Nano Accounts]: https://docs.nano.org/integration-guides/the-basics/
[Signing, Hashing and Key Derivation]: https://docs.nano.org/protocol-design/signing-hashing-and-key-derivation/
[Account Encoding Implementation]: https://github.com/nanocurrency/nano-node/blob/69027a484b54b925bc9bec10d7ff5f8e6081f23d/nano/lib/numbers.cpp

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
