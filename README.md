# RAAKH Explorer

**Blockchain exploration and analytics** · [RAAKH Network](https://github.com/RaakhNet) — Transportation & Logistics

**Status:** Interface prototype; supported networks and data quality are not yet finalized.  
**License:** Repository-level license not established.

## Overview

RAAKH Explorer is a standalone browser interface intended to help developers and network participants inspect blockchain activity and verify evidence associated with RAAKH and, eventually, compatible EVM networks.

[Published interface](https://soheil.info/explorer/)

## Current implementation

The repository contains a static HTML interface and JavaScript JSON-RPC client. The code currently targets `https://rpc.raakh.net`. The interface includes address, transaction hash and block queries, time-range inputs, transaction tables and balance display. Token classification and decoding are preliminary. These are code-level observations, not independently validated end-to-end functionality.

## Data sources and limitations

- Current configured source: RAAKH EVM JSON-RPC; endpoint reachability, chain ID and historical coverage require verification.
- No validated multi-network support or authoritative indexing service is established in the inspected implementation.
- RPC responses are not a guarantee of finality, completeness or correctly decoded token metadata.

## Getting started

Serve the static files from the repository root with `python3 -m http.server 8000` and open `http://localhost:8000`. Actual data retrieval depends on the configured endpoint and browser CORS support.

## Development roadmap

1. Confirm supported network configurations and canonical data sources; add connection and chain-ID checks.
2. Verify transaction, receipt, block, balance and token decoding; correct asset units and error handling.
3. Add efficient indexing, pagination, historical queries and data freshness indicators.
4. Build dedicated transaction, address, block and contract views; consider multi-EVM support.
5. Add FFN evidence references and related analytics only after message schemas are defined.
6. Add tests, operational monitoring, responsive interface improvements and verified screenshots when the UI stabilizes.

No screenshots are included at this stage.

## RAAKH ecosystem

[Organization](https://github.com/RaakhNet) · [Ecosystem portal](https://soheil.info/raakhnet/) · [FFN](https://github.com/RaakhNet/ffn) · [SCF](https://github.com/RaakhNet/scf) · [Blockchain portal](https://github.com/RaakhNet/RAAKH-Network) · [Explorer](https://github.com/RaakhNet/explorer)
