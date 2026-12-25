# Crypto and Web3: data sources

Written by `python catalog.py render` from `sources.json`. Do not edit by hand.

12 sources. 10 answered a request made without an account or key.

| Source | What it holds | Run by | Role | Works without an account | Checked |
|---|---|---|---|---|---|
| [1inch](https://business.1inch.com/portal/documentation) | Swap quotes and routes across exchanges | 1inch Network | aggregator | Not tested | 2026-12-25 |
| [Bitcoin Improvement Proposals](https://github.com/bitcoin/bips) | Design documents for Bitcoin | Bitcoin community | authority | [Yes](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki) | 2026-12-25 |
| [CoinGecko](https://docs.coingecko.com/) | Prices, volumes and metadata for tokens and exchanges | CoinGecko | aggregator | [Yes](https://api.coingecko.com/api/v3/ping) | 2026-12-25 |
| [CoW Protocol](https://docs.cow.fi/) | Batch-auction orders, quotes and settlements | CoW DAO | aggregator | [Yes](https://api.cow.fi/mainnet/api/v1/version) | 2026-12-25 |
| [DefiLlama](https://defillama.com/docs/api) | Value locked, volumes, fees, stablecoins and recorded hacks across chains | DefiLlama | aggregator | [Yes](https://api.llama.fi/v2/chains) | 2026-12-25 |
| [Dune](https://docs.dune.com/api-reference/overview/introduction) | SQL queries over decoded blockchain data | Dune Analytics | aggregator | Not tested | 2026-12-25 |
| [Ethereum application standards (ERCs)](https://github.com/ethereum/ERCs) | Token, wallet and contract interface standards | Ethereum community | authority | [Yes](https://raw.githubusercontent.com/ethereum/ERCs/master/README.md) | 2026-12-25 |
| [Ethereum Improvement Proposals](https://eips.ethereum.org/) | Standards for the Ethereum protocol | Ethereum community | authority | [Yes](https://raw.githubusercontent.com/ethereum/EIPs/master/README.md) | 2026-12-25 |
| [Jupiter](https://dev.jup.ag/) | Swap quotes and token data on Solana | Jupiter | aggregator | [Yes](https://api.jup.ag/tokens/v2/search?query=SOL) | 2026-12-25 |
| [mempool.space](https://mempool.space/docs/api/rest) | Bitcoin blocks, unconfirmed transactions and fee estimates | Mempool Open Source Project | aggregator | [Yes](https://mempool.space/api/v1/fees/recommended) | 2026-12-25 |
| [OFAC sanctions list](https://ofac.treasury.gov/sanctions-list-service) | Sanctioned parties, including listed digital currency addresses | US Treasury | authority | [Yes](https://sanctionslistservice.ofac.treas.gov/api/PublicationPreview/exports/SDN.CSV) | 2026-12-25 |
| [SEC EDGAR](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | Company and fund filings, including digital asset issuers | US Securities and Exchange Commission | authority | [Yes](https://data.sec.gov/submissions/CIK0001679788.json) | 2026-12-25 |

## What the columns mean

- **authority**: publishes the original record.
- **aggregator**: collects records from others.
- **Works without an account**: one request, with no account or key, was answered on
  the date shown. It does not mean every part of the service is free, and it says
  nothing about reuse rights. Read the source's own terms before using its data.
- **Not tested**: we have no address that reliably answers a program without an account.

Being listed is not a recommendation, and the order is alphabetical.
