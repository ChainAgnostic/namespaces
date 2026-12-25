---
namespace-identifier: nano-caip2
title: Nano Namespace - Chains
author: dhyabi2 (@dhyabi2)
discussions-to: https://github.com/ChainAgnostic/namespaces/pull/244
status: Draft
type: Standard
created: 2026-12-22
requires: CAIP-2
---

# CAIP-2

*For context, see the [CAIP-2][] specification.*

## Rationale

In [CAIP-2][] a general blockchain identification scheme is defined.
This is the implementation of CAIP-2 for Nano.
Nano networks are identified by the names used for them in Nano documentation and in existing Nano integrations: `mainnet`, `betanet` and `testnet`.
Each name maps one-to-one to the network name the reference node uses internally (the value accepted by `nano_node --network` and returned as `network` by the node's `version` RPC), and each network has one genesis open block, whose hash the same RPC returns as `network_identifier`.

## Syntax

The namespace `nano` refers to the Nano protocol and the networks of its reference implementation, [nano-node][].

### Reference Definition

The registered references are:

| Network | `version` RPC `network` | CAIP-2 identifier |
|---------|-------------------------|-------------------|
| Main network | `live` | `nano:mainnet` |
| Public beta network | `beta` | `nano:betanet` |
| Test network | `test` | `nano:testnet` |

A conformant CAIP-2 identifier MUST match:

```regex
^nano:(mainnet|betanet|testnet)$
```

Only the references listed in this profile are conformant.
The node's internal names (`live`, `beta`, `test`) are not references; they are what the resolution method below maps from.
The node's local `dev` network is not registered, because it does not identify a shared network.
A future public network can be added with a distinct reference and genesis block through an update to this profile.

The registered genesis open block hashes are:

| Network | Genesis open block hash (`network_identifier`) |
|---------|------------------------------------------------|
| `mainnet` | `991CF190094C00F0B68E2E5F75F6BEE95A2E0BD93CEAA4A6734DB9F19B728948` |
| `betanet` | `E1227CF974C1455A8B630433D94F3DDBF495EEAC9ADD2481A4A1D90A0D00F488` |
| `testnet` | `B1D60C0B886B57401EF5A1DAA04340E53726AA6F4D706C085706F31BBD100CEE` |

Each is the BLAKE2b-256 hash of the genesis open block (its source, representative and account fields) defined in [nano-node's network parameters][Network Parameters].
The `testnet` value is the hash of the default test genesis block.
The reference node lets an operator replace the test genesis with the `NANO_TEST_GENESIS_BLOCK` environment variable; a node that reports `network` `test` with a different `network_identifier` is on a private test network and MUST NOT be identified as `nano:testnet`.
The `mainnet` value is also the `open_block` of the genesis account `nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3` on the main network.

### Resolution Method

To resolve a blockchain reference for the Nano namespace, send the `version` action to a node's JSON RPC.

#### Example Request

```bash
curl -s -H 'Content-Type: application/json' -d '{"action": "version"}' http://localhost:7076
```

#### Example Response (partial)

```json
{
  "rpc_version": "1",
  "protocol_version": "21",
  "node_vendor": "Nano V28.2",
  "network": "live",
  "network_identifier": "991CF190094C00F0B68E2E5F75F6BEE95A2E0BD93CEAA4A6734DB9F19B728948"
}
```

The returned `network` value maps to the reference as follows:

| `version` RPC `network` | CAIP-2 reference |
|-------------------------|------------------|
| `live` | `mainnet` |
| `beta` | `betanet` |
| `test` | `testnet` |

For example, the response above resolves to `nano:mainnet`.
A client SHOULD also compare `network_identifier` with the registered genesis hash for that reference and reject a mismatch.
Any other `network` value (such as `dev`) does not resolve to a registered reference.

The response is self-reported by the connected node.
Applications that need authenticated network identification SHOULD use a trusted or self-hosted node.

### Backwards Compatibility

Not applicable.

## Test Cases

This is a list of manually composed examples:

```text
# Nano main network
nano:mainnet

# Nano public beta network
nano:betanet

# Nano test network (default test genesis)
nano:testnet
```

Not conformant:

```text
# Internal node name used instead of the registered reference
nano:live

# Local development network, not registered
nano:dev
```

## References

- [Nano RPC Protocol][] - The `version` action and its `network` and `network_identifier` fields
- [Network Parameters][] - Genesis blocks of the live, beta, test and dev networks, and the test-genesis override
- [Beta Network][] - The public beta network and how to join it
- [nano-node][] - Reference node implementation

[CAIP-2]: https://chainagnostic.org/CAIPs/caip-2
[Nano RPC Protocol]: https://docs.nano.org/commands/rpc-protocol/
[Network Parameters]: https://github.com/nanocurrency/nano-node/blob/69027a484b54b925bc9bec10d7ff5f8e6081f23d/nano/secure/network_params.cpp
[Beta Network]: https://docs.nano.org/running-a-node/beta-network/
[nano-node]: https://github.com/nanocurrency/nano-node

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
