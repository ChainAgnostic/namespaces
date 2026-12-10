---
namespace-identifier: srcless-caip2
title: SourceLess Network - Blockchain ID Specification
author: ["SourceLess team (@alexccoin)"]
discussions-to: <OWNER: URL of this pull request once opened, or a GitHub discussion>
status: Draft
type: Standard
created: 2026-12-10
requires: ["CAIP-2"]
---

# CAIP-2

_For context, see the [CAIP-2][] specification._

## Introduction

A SourceLess chain is identified by a decimal `chainId`, fixed in its genesis specification.
The public network, SourceLess Asgard, is `chainId` 1313.
Other networks built from the same node software carry their own `chainId` and their own genesis hash.

Each chain also has a 32-byte genesis hash, computed over its genesis specification.
Transaction signatures bind to this hash, so a transaction signed for one SourceLess chain does not execute on another.
This profile uses the `chainId` as the [CAIP-2][] reference and uses the genesis hash to confirm that a node really serves the chain the reference names.

## Specification

### Semantics

The input is the `chainId` that a SourceLess node returns from its JSON-RPC `genesis` and `getStatus` methods.
The `chainId` is a positive integer fixed at genesis and never changed afterwards.
Protocol rule upgrades activate at a block height on the same chain and do not change the `chainId` or the genesis hash.

### Syntax

The namespace is `srcless`.
The reference is the `chainId` in decimal, with no leading zeros and no prefix:

```
srcless:<chainId>
```

The reference MUST match:

```
^[1-9][0-9]{0,31}$
```

### Resolution Mechanics

To confirm that an endpoint serves the chain a `srcless:<chainId>` identifier names, call the JSON-RPC `genesis` method.
Parameters are passed as a named object.

Request:

```json
{"jsonrpc":"2.0","id":1,"method":"genesis","params":{}}
```

Response from `https://rpc.xplstr.org` on 2026-12-10:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "genesisHashHex": "1cf8655125cc1bbbc0ca06a491f53775499785c349b4d0f5748d5ea170e517bf",
    "chainId": 1313,
    "chainBinding": "1cf8655125cc1bbbc0ca06a491f53775499785c349b4d0f5748d5ea170e517bf",
    "identityChainBinding": "1cf8655125cc1bbbc0ca06a491f53775499785c349b4d0f5748d5ea170e517bf"
  }
}
```

A consumer MUST check both values:

1. `result.chainId` equals the reference.
2. `result.genesisHashHex` equals the genesis hash pinned for that reference in the [Test Cases](#test-cases) section.

A node whose `chainId` matches but whose genesis hash does not is serving a different chain and MUST be rejected.

The same pair is available over the read-only REST API at `GET https://api.xplstr.org/v1/network`:

```json
{"chainId":1313,"genesisHashHex":"1cf8655125cc1bbbc0ca06a491f53775499785c349b4d0f5748d5ea170e517bf","network":"asgard","displayName":"Asgard","note":"This is Asgard: its chain id and genesis hash match the register's pin."}
```

SourceLess nodes do not serve Ethereum JSON-RPC methods.
A call to `eth_chainId` returns error `-32601` ("there is no method 'eth_chainId' on this endpoint").

## Rationale

The `chainId` is short, stable and already shown to users by the node and the explorer.
Using it keeps identifiers readable, in the way `eip155:1` is.
A truncated genesis hash, in the style of `bip122`, would be self-verifying but harder to read.
This profile gets the same safety by requiring the genesis hash check in [Resolution Mechanics](#resolution-mechanics).

### Backwards Compatibility

This is the first [CAIP-2][] profile for the `srcless` namespace, so there are no legacy identifiers.

## Test Cases

SourceLess Asgard (public network):

```
srcless:1313
```

Pinned genesis hash for `srcless:1313`:

```
1cf8655125cc1bbbc0ca06a491f53775499785c349b4d0f5748d5ea170e517bf
```

Invalid:

```
# Leading zero
srcless:01313

# Hexadecimal reference
srcless:0x521

# Namespace in upper case
SRCLESS:1313
```

## Additional Considerations

A [CAIP-10][] profile for SourceLess account addresses can follow.
SourceLess v1 addresses contain the `_` character, which [CAIP-10][] does not allow in `account_address`, so that profile needs to define a mapping.

## References

- [JSON-RPC endpoint][rpc] - public read-only endpoint that serves `genesis` and `getStatus`
- [REST API][api] - read-only API; `GET /v1/network` returns the `chainId` and genesis hash, described in the [OpenAPI document][openapi]
- [Asgard explorer][explorer] - public block explorer for `srcless:1313`
- [Asgard documentation][docs] - technical documentation for the chain

[CAIP-2]: https://chainagnostic.org/CAIPs/caip-2
[CAIP-10]: https://chainagnostic.org/CAIPs/caip-10
[rpc]: https://rpc.xplstr.org
[api]: https://api.xplstr.org/v1
[openapi]: https://api.xplstr.org/v1/openapi.json
[explorer]: https://asgard.xplstr.org
[docs]: https://asgard.xplstr.org/get/documentation.html

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
