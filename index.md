---
layout: home
title: "Wickra Proof — Proof-of-Backtest with a canonical blake3 hash"
titleTemplate: false

hero:
  name: "Wickra Proof "
  text: "Proof-of-Backtest."
  tagline: "Turn a (spec, data) pair into a deterministic report and a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages."
  image:
    src: /wickra-mark.svg
    alt: "Wickra Proof"
    width: 320
    height: 320
  actions:
    - theme: brand
      text: View on GitHub
      link: https://github.com/wickra-lib/wickra-proof
    - theme: alt
      text: How it works
      link: /about

features:
  - icon: 🔒
    title: "A hash, not a screenshot"
    details: "The output is a canonical report and its blake3 digest. Two people with the same spec and the same data get the same 64 hex characters, or one of them is wrong."
  - icon: 🌍
    title: "Ten languages, one digest"
    details: "The report is canonicalised — sorted keys, quantised floats — before it is hashed, so the digest is identical whether it was produced from Rust, Python, Go or R."
  - icon: 📄
    title: "The spec is data"
    details: "A strategy is a JSON document, so what was proved is exactly what can be handed to someone else and run again."
  - icon: ⚙️
    title: "Built on the core"
    details: "The same deterministic engine and the same 495 indicators as the rest of the stack — the proof is over the arithmetic everything else already shares."
---

<script setup>
const installTabs = [
  { label: 'Python', lang: 'bash', code: 'pip install wickra-proof' },
  { label: 'Node', lang: 'bash', code: 'npm install wickra-proof' },
  { label: 'Rust', lang: 'bash', code: 'cargo add wickra-proof-core' },
  { label: 'WASM', lang: 'bash', code: 'npm install wickra-proof-wasm' },
  { label: 'C', lang: 'bash', code: '# prebuilt header + library from GitHub releases:\n# github.com/wickra-lib/wickra-proof/releases' },
  { label: 'C#', lang: 'bash', code: 'dotnet add package Wickra.Proof' },
  { label: 'Go', lang: 'bash', code: 'go get github.com/wickra-lib/wickra-proof-go' },
  { label: 'Java', lang: 'xml', code: '<!-- Maven Central -->\n<dependency>\n  <groupId>org.wickra</groupId>\n  <artifactId>wickra-proof</artifactId>\n  <version>0.2.3</version>\n</dependency>' },
  { label: 'R', lang: 'r', code: 'install.packages("wickraproof", repos = "https://wickra-lib.r-universe.dev")' },
]
</script>

## Install

Prove in one language, verify in another: the hash does not depend on which of these
packages computed it.

<InstallTabs :tabs="installTabs" />

The first proof, language by language: [API pages](/api/rust).

## Built on the Wickra core

`prove` runs [`wickra-backtest`](https://github.com/wickra-lib/wickra-backtest), sorts and
rounds its report into the canonical form and hashes that with blake3. The proof names the
engine version, because a new engine may give a new report.
To answer a claimed report with a verdict instead of a hash, use
[Wickra Verify](https://verify.wickra.org); to keep the strategy secret,
[Wickra ZK](https://zk.wickra.org).

> A reproduced hash proves the arithmetic. Whether the backtest was honest is still up to you.
> The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
