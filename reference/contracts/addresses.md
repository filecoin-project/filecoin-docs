---
description: >-
  Filecoin warm storage contract addresses, chain IDs and RPC endpoints for Mainnet and the Calibration Testnet.
---

# Contract addresses

**Filecoin warm storage contract addresses, chain IDs and RPC endpoints for Mainnet and the Calibration Testnet.** The Filecoin SDK has these built in, so you only need them to call a contract directly. Archival storage (archival storage) contracts are listed under [Archival storage (PoRep Market)](#archival-storage-porep-market).

## Networks

|  | Mainnet | Calibration Testnet |
| --- | --- | --- |
| Chain ID | 314 | 314159 |
| Token | FIL | tFIL |
| RPC | `https://filecoin.chain.love/rpc/v1` | `https://calibration.filecoin.chain.love/rpc/v1` |
| Explorer | [filecoin.blockscout.com](https://filecoin.blockscout.com) | [filecoin-testnet.blockscout.com](https://filecoin-testnet.blockscout.com) |

## Mainnet

| Contract | Address |
| --- | --- |
| Filecoin Warm Storage Service | `0x8408502033C418E1bbC97cE9ac48E5528F371A9f` |
| Filecoin Warm Storage Service StateView (legacy: read from the FWSS proxy instead) | `0xcf184Ab1FD8D1a563054d30Aa1fFb08136998172` |
| PDP Verifier | `0xBADd0B92C1c71d02E7d520f64c0876538fa2557F` |
| Filecoin Pay | `0x23b1e018F08BB982348b15a86ee926eEBf7F4DAa` |
| USDFC token | `0x80B98d3aa09ffff255c3ba4A241111Ff1262F045` |
| Service Provider Registry | `0xf55dDbf63F1b55c3F1D4FA7e339a68AB7b64A5eB` |
| Session Key Registry | `0x74FD50525A958aF5d484601E252271f9625231aB` |
| Endorsements | `0x59eFa2e8324E1551d46010d7B0B140eE2F5c726b` |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` |

## Calibration Testnet

| Contract | Address |
| --- | --- |
| Filecoin Warm Storage Service | `0x02925630df557F957f70E112bA06e50965417CA0` |
| Filecoin Warm Storage Service StateView (legacy: read from the FWSS proxy instead) | `0x1B68d64f01bAa42014B9774605867BF4eDC0320f` |
| PDP Verifier | `0x85e366Cf9DD2c0aE37E963d9556F5f4718d6417C` |
| Filecoin Pay | `0x09a0fDc2723fAd1A7b8e3e00eE5DF73841df55a0` |
| USDFC token | `0xb3042734b608a1B16e9e86B374A3f3e389B4cDf0` |
| Service Provider Registry | `0x839e5c9988e4e9977d40708d0094103c0839Ac9D` |
| Session Key Registry | `0x518411c2062E119Aaf7A8B12A2eDf9a939347655` |
| Endorsements | `0xAA2f7CfC7ecAc616EC9C1f6d700fAd19087FAC84` |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` |

## Archival storage (PoRep Market)

Archival storage runs on Mainnet only. These are the proxy addresses of the PoRep Market contracts on Mainnet:

| Contract | Address |
| --- | --- |
| PoRep Market | `0x02328379543e47bA8AeD039B08aA8cC836584E74` |
| SP Registry (PoRep Market) | `0x929CB130db8c2186f0a16809B7E5e25d6Aad5608` |
| Validator Factory | `0x655634a735245FD8A7e84F7A73cadc59277E5c7c` |
| Sector Evidence Adapter | `0x207E4965691D658bcD5239d689887d0E9C9e8233` |
| SLI Oracle | `0x262f148B10858A09343392D3daCc05A072a0250e` |
| SLI Scorer | `0x4Ea6b6f6125E51Aa90554450aefeD251D69F1D50` |
| PoRep Market View Helper | `0xf989F4d004409bdf185d5d1CAddB2BBd8f26a025` |

PoRep Market deals are paid through the same Filecoin Pay contract as warm storage. See [PoRep Market contracts](porep-market.md).

## Next steps

* [Filecoin Warm Storage Service contract](fwss.md): the functions of the main storage contract.
* [Filecoin Pay contract](filecoin-pay.md): deposits, operator approvals and payment rails.
* [PDP Verifier contract](pdp-verifier.md): the contract that checks storage proofs.
* [Service Provider Registry contract](service-provider-registry.md): how providers register.
* [PoRep Market contracts](porep-market.md): the contracts behind archival storage.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/reference/contracts/addresses)
