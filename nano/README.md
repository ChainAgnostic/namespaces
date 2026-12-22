---
namespace-identifier: nano
title: Nano Ecosystem
author: dhyabi2 (@dhyabi2)
discussions-to: https://github.com/ChainAgnostic/namespaces/pulls?q=is%3Apr+nano
status: Draft
type: Informational
created: 2026-12-22
requires: ["CAIP-2", "CAIP-10"]
---

# Namespace for Nano

## Introduction

Nano (ticker XNO) is a feeless, proof-of-stake-voted cryptocurrency.
It has no mining, no transaction fees and no smart contracts: the ledger only moves one native asset between accounts.
Instead of a single chain of blocks, Nano uses a block-lattice: every account has its own chain of blocks, and only the account's owner can add blocks to it.
A payment is two blocks, a send block on the sender's chain and a receive block on the recipient's chain.
Conflicts are settled by Open Representative Voting, in which every account delegates its balance as voting weight to a representative node of its choice.

Nano shares no address format, transaction format, signing scheme or RPC protocol with Bitcoin-family or EVM chains, so it is described as its own namespace.

## Rationale

Nano accounts are 256-bit Ed25519 public keys, where the hash function inside Ed25519 is BLAKE2b-512 instead of SHA-512.
They are written as `nano_` followed by 60 characters of a Base32 alphabet: 52 characters for the public key and 8 for a BLAKE2b-40 checksum.
The same account string is valid on every Nano network, because it encodes only a public key.
Networks are told apart by their genesis open block, which the node's `version` RPC reports as `network_identifier` together with the network name.

Amounts are integers in "raw": 1 XNO is 10^30 raw.

## Syntax

The namespace `nano` refers to the Nano protocol as implemented by the reference node, [nano-node][], and by compatible implementations.
The registered networks are the main network (`live`) and the public beta network (`beta`); see the [CAIP-2 profile][].

## Governance

Nano has no on-chain governance and no protocol treasury.
The protocol is specified by the reference implementation and the [Living Whitepaper][], both developed in the open by the Nano Foundation and other contributors in the [nanocurrency GitHub organization][].
Protocol changes take effect when node operators, and in particular representatives holding voting weight, upgrade to a release that contains them.

This namespace profile documents identifiers already used by Nano nodes and wallets: the network names that `nano_node --network` accepts and that the `version` RPC returns, and the `nano_` account encoding.
Changes to this profile are reviewed through the CASA namespace process and should be informed by Nano community discussion and implementation evidence.

## References

- [Nano][] - Project website
- [Living Whitepaper][] - Protocol design, block-lattice and Open Representative Voting
- [Nano Documentation][] - Integration guides, RPC protocol and node operation
- [nano-node][] - Reference node implementation
- [Signing, Hashing and Key Derivation][] - Account keys, Ed25519 with BLAKE2b, and account encoding

[Nano]: https://nano.org/
[Living Whitepaper]: https://docs.nano.org/living-whitepaper/
[Nano Documentation]: https://docs.nano.org/
[nano-node]: https://github.com/nanocurrency/nano-node
[nanocurrency GitHub organization]: https://github.com/nanocurrency
[Signing, Hashing and Key Derivation]: https://docs.nano.org/protocol-design/signing-hashing-and-key-derivation/
[CAIP-2 profile]: ./caip2.md

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
