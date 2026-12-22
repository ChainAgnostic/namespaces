---
namespace-identifier: nano-caip2
title: Nano Namespace - Chains
author: dhyabi2 (@dhyabi2)
discussions-to: https://github.com/ChainAgnostic/namespaces/pulls?q=is%3Apr+nano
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
Nano networks are identified by the network names the reference node uses for them: the value accepted by `nano_node --network` and returned as `network` by the node's `version` RPC.
Each name corresponds to one genesis open block, whose hash the same RPC returns as `network_identifier`.

## Syntax

The namespace `nano` refers to the Nano protocol and the networks of its reference implementation, [nano-node][].

### Reference Definition

The registered references are:

| Network | `version` RPC `network` | CAIP-2 identifier |
|---------|-------------------------|-------------------|
| Main network | `live` | `nano:live` |
| Public beta network | `beta` | `nano:beta` |

Only the references listed in this profile are conformant.
The node also knows a `test` network, whose genesis can be replaced by an environment variable, and a local `dev` network; neither identifies a single public network, so they are not registered here.
A future public network can be added with a distinct reference and genesis block through an update to this profile.

The registered genesis open block hashes are:

| Network | Genesis open block hash (`network_identifier`) |
|---------|------------------------------------------------|
| `live` | `991CF190094C00F0B68E2E5F75F6BEE95A2E0BD93CEAA4A6734DB9F19B728948` |
| `beta` | `E1227CF974C1455A8B630433D94F3DDBF495EEAC9ADD2481A4A1D90A0D00F488` |

Both are the BLAKE2b-256 hash of the genesis open block (its source, representative and account fields) defined in [nano-node's network parameters][Network Parameters].
The `live` value is also the `open_block` of the genesis account `nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3` on the main network.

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

The returned `network` value maps directly to the reference: `live` resolves to `nano:live`.
A client SHOULD also compare `network_identifier` with the registered genesis hash for that reference and reject a mismatch.

The response is self-reported by the connected node.
Applications that need authenticated network identification SHOULD use a trusted or self-hosted node.

### Backwards Compatibility

Not applicable.

## Test Cases

This is a list of manually composed examples:

```text
# Nano main network
nano:live

# Nano public beta network
nano:beta
```

## References

- [Nano RPC Protocol][] - The `version` action and its `network` and `network_identifier` fields
- [Network Parameters][] - Genesis blocks of the live, beta, test and dev networks
- [Beta Network][] - The public beta network and how to join it
- [nano-node][] - Reference node implementation

[CAIP-2]: https://chainagnostic.org/CAIPs/caip-2
[Nano RPC Protocol]: https://docs.nano.org/commands/rpc-protocol/
[Network Parameters]: https://github.com/nanocurrency/nano-node/blob/69027a484b54b925bc9bec10d7ff5f8e6081f23d/nano/secure/network_params.cpp
[Beta Network]: https://docs.nano.org/running-a-node/beta-network/
[nano-node]: https://github.com/nanocurrency/nano-node

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
