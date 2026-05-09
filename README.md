# adamant-bridge-stablecoins

The stablecoin → ADM burn-to-mint bridge for Adamant Protocol.

Supports burning USDT and USDC (on their respective issuing chains — Ethereum, Tron, etc.) for ADM at the protocol-defined rate.

## Status

Pre-alpha. Forthcoming alongside the reference implementation.

## What this is

Smart contracts and relayer infrastructure for stablecoin → ADM burns. Each supported stablecoin and source chain gets a dedicated module within this repository.

## Supported assets at launch

- USDT on Ethereum
- USDC on Ethereum
- USDT on Tron (forthcoming)
- USDC on Solana (forthcoming)

Rate: 1 USDT = 20 ADM. 1 USDC = 20 ADM.

## Acknowledgment of issuer dependency

Stablecoins (USDT, USDC) are issued by centralised entities (Tether, Circle). Burning them conveys proof of permanent destruction at the moment of burn. After the burn, Adamant has no further dependency on the issuers — the ADM is minted, the relationship ends.

This dependency is bounded to the moment of burn and does not extend to ongoing chain operation.

## License

Apache License 2.0. See `LICENSE`.

## Links

- Protocol: [adamant](https://github.com/adamant-protocol/adamant)
- Specification: [adamant-spec](https://github.com/adamant-protocol/adamant-spec)
- Other bridges: [adamant-bridge-bitcoin](https://github.com/adamant-protocol/adamant-bridge-bitcoin), [adamant-bridge-ethereum](https://github.com/adamant-protocol/adamant-bridge-ethereum)
