---
namespace-identifier: srcless
title: SourceLess Network (SourceLess Asgard)
author: ["SourceLess team (@alexccoin)"]
discussions-to: <OWNER: URL of this pull request once opened, or a GitHub discussion>
status: Draft
type: Informational
created: 2026-12-10
requires: ["CAIP-2"]
---

# Namespace for the SourceLess Network

The SourceLess Network runs its own layer-1 blockchain, SourceLess Asgard.
Asgard is not an EVM chain and has no EIP-155 chain ID in the Ethereum sense.
It is account-based, with Ed25519 account keys.
Addresses take the form `zk13str_<40 hex>_<4 hex>`, and accounts can also hold human-readable STR.domain names such as `STR.treasury`.
The native asset is STR, the SourceLess utility cryptocurrency, with 13 decimals and a capped supply of 63,000,000,000.

Every SourceLess chain is identified by two values fixed at genesis: a decimal `chainId` and a 32-byte genesis hash.
Asgard, the public network, is `chainId` 1313.
This namespace uses the `chainId` as the [CAIP-2][] reference and pins the genesis hash for verification; see the [CAIP-2 profile][CAIP-2 Profile].

## Rationale

The namespace string `srcless` is an abbreviation of SourceLess, shortened to fit the [CAIP-2][] namespace limit of eight characters.
It names the family of chains built on the SourceLess node software rather than a single network, so that the public network and any test or development network built on the same software sit under one namespace and differ only in their reference.

A decimal `chainId` was chosen over a hash prefix because it is what the node reports in its status and genesis responses, and because it does not change across protocol rule upgrades.
A `chainId` alone is not proof of identity, since a chain built from the same software can declare any value at genesis.
The [CAIP-2 profile][CAIP-2 Profile] therefore requires checking the genesis hash, which is the value transaction signatures bind to.

## Governance

Consensus rules on Asgard are versioned and activate at a block height.
The rule versions in force and any scheduled activation are published by the node itself through the JSON-RPC method `consensusSchedule`.
A new activation is appended by an on-chain vote.
As of 2026-12-10, rule version 3 has been in force since height 0, and nothing further is scheduled.

Changes to this namespace profile are proposed in the SourceLess community channel: https://telegram.me/sourceless.

## References

- [SourceLess website][website] - project home page
- [Asgard explorer][explorer] - blocks, transactions, addresses and STR.domain names
- [Asgard documentation][docs] - technical documentation for the chain
- [Inside Asgard][inside] - explainers on how the chain works
- [REST API][api] - read-only API, with an [OpenAPI description][openapi]
- [JSON-RPC endpoint][rpc] - public read-only JSON-RPC (named parameters)

[CAIP-2]: https://chainagnostic.org/CAIPs/caip-2
[CAIP-2 Profile]: ./caip2.md
[website]: https://www.sourceless.net
[explorer]: https://asgard.xplstr.org
[docs]: https://asgard.xplstr.org/get/documentation.html
[inside]: https://asgard.xplstr.org/get/inside/
[api]: https://api.xplstr.org/v1
[openapi]: https://api.xplstr.org/v1/openapi.json
[rpc]: https://rpc.xplstr.org

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
