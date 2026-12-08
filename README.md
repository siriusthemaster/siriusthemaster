**Sirius**

Ethereum developer focused on privacy and post-quantum stealth payments in the wallet layer. Independent implementer of ERC-8441 scheme 3 (hybrid ML-KEM-768 and secp256k1 stealth addresses). ERC-8441 is by namnc.

Site: [sirius.gwei.limo](https://sirius.gwei.limo) · ephemeral: [ephemeral.money](https://ephemeral.money)

[![npm stealth-receive](https://img.shields.io/npm/v/@ephmoney/stealth-receive?label=%40ephmoney%2Fstealth-receive)](https://www.npmjs.com/package/@ephmoney/stealth-receive)
[![npm erc8441-ts](https://img.shields.io/npm/v/erc8441-ts?label=erc8441-ts)](https://www.npmjs.com/package/erc8441-ts)
[![npm snap](https://img.shields.io/npm/v/eph-private-receive-snap?label=eph-private-receive-snap)](https://www.npmjs.com/package/eph-private-receive-snap)

**Highlights**

- **ERC-8441 conformance suite:** 19 cases, and 5 implementations pass 19/19, including the ERC author's Rust reference and Tacit. [conformance/](https://github.com/siriusthemaster/erc8441-ts/tree/main/conformance)
- **Mainnet stealth payment:** announced on the canonical ERC-5564 Announcer, [tx 0x59cd...8243](https://etherscan.io/tx/0x59cd33381adb6aa19f551f6c79bba2d5494026a4a2fd9c785c925fd7fb248243)
- **Stealth exits in Tacit:** ERC-5564 and ERC-8441 stealth withdrawals merged into z0r0z/tacit in 4 PRs: [PR 221](https://github.com/z0r0z/tacit/pull/221), [PR 224](https://github.com/z0r0z/tacit/pull/224), [PR 233](https://github.com/z0r0z/tacit/pull/233), [PR 235](https://github.com/z0r0z/tacit/pull/235)
- **Gas measurements:** [Post-quantum stealth payments after Glamsterdam](https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337) on ethresear.ch, with the scripts in [pq-measure](https://github.com/siriusthemaster/pq-measure)

**Standards work**

- **ERC-8441:** independent TypeScript implementation, [erc8441-ts](https://github.com/siriusthemaster/erc8441-ts), plus the conformance suite above
- **ERC-8543** (Post-Quantum Recovery Registry, [ERCs PR 2313](https://github.com/ethereum/ERCs/pull/2313)): backup module and entry reading with test vectors in [erc8441-ts](https://github.com/siriusthemaster/erc8441-ts/pull/8), and [a comment on the PR](https://github.com/ethereum/ERCs/pull/2313#issuecomment-7513640377)
- **Post-Quantum Account Facts** ([ERCs PR 2327](https://github.com/ethereum/ERCs/pull/2327)): reader for the tracker procedure, with anvil vectors, in [stealth-receive](https://github.com/siriusthemaster/stealth-receive)
- **EIP discussions:** stealth outputs and post-quantum key migration on [EIPs PR 12803](https://github.com/ethereum/EIPs/pull/12803#issuecomment-7480596190) and the [PQ-EL breakout, ethereum/pm issue 2334](https://github.com/ethereum/pm/issues/2334#issuecomment-7525060611)

**Open upstream pull requests**

- [ethereum/kohaku PR 459](https://github.com/ethereum/kohaku/pull/459): stealth package with ERC-5564 scheme 1 and ERC-6538 helpers
- [ethereum/kohaku PR 461](https://github.com/ethereum/kohaku/pull/461): ERC-8441 scheme 3 stealth, ERC-6538 register and lookup, send, scan and withdraw
- [ethereum/kohaku PR 378](https://github.com/ethereum/kohaku/pull/378): privacy pools, warn or block withdrawals to the note depositor
- [walletbeat/walletbeat PR 1865](https://github.com/walletbeat/walletbeat/pull/1865): track ERC-6538 next to ERC-5564
- [0xbow-io/privacy-pools-core PR 141](https://github.com/0xbow-io/privacy-pools-core/pull/141): stealth withdrawals, pay a one-time ERC-5564 address and announce it in the same tx
- [0xbow-io/privacy-pools-v2-monorepo PR 10](https://github.com/0xbow-io/privacy-pools-v2-monorepo/pull/10): bind the full ERC-5564 announcement in relayAndAnnounce

**Shipping**

- [erc8441-ts](https://github.com/siriusthemaster/erc8441-ts): independent ERC-8441 scheme 3 implementation in TypeScript, with the conformance suite
- [stealth-receive](https://github.com/siriusthemaster/stealth-receive): wallet kit for one-day stealth receive integration
- [eph-private-receive-snap](https://github.com/siriusthemaster/eph-private-receive-snap): MetaMask Snap for private receive
- [7702-receive](https://github.com/siriusthemaster/7702-receive): private receive for EIP-7702 EOAs and smart accounts
- [pq-measure](https://github.com/siriusthemaster/pq-measure): ERC-8441 gas measurement notes and the pq-recover reference checker

Sirius
