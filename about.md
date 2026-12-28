# About Wickra Proof

Turn a (spec, data) pair into a deterministic report and a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages.

## What it does

Wickra Proof takes a strategy specification and a dataset, recomputes the backtest deterministically, and emits the report together with the blake3 hash of its canonical form. The hash is the artefact: it is short enough to publish and exact enough that recomputing it is a real check.

## Why it exists

A backtest screenshot proves nothing. A number anyone can independently recompute from the same two inputs is a claim that can be checked rather than believed.

## Open source

Prover, verifier and the golden proofs every binding must reproduce are in
[wickra-lib/wickra-proof](https://github.com/wickra-lib/wickra-proof). License:
[MIT](https://github.com/wickra-lib/wickra-proof/blob/main/LICENSE-MIT) or
[Apache-2.0](https://github.com/wickra-lib/wickra-proof/blob/main/LICENSE-APACHE).

## Disclaimer

A proof fixes what a backtest computed. It does not make the strategy a good one.
The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
