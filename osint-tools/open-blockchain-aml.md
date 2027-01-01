---
description: Check cryptocurrency wallet addresses against sanctions lists and inspect direct transfers in a local transaction graph.
---

# Open Blockchain AML

| **Open Blockchain AML** | **Quick Overview** |
| --- | --- |
| URL | [Source code and installation](https://github.com/randomfish-svg/Open-Blockchain-AML) |
| What it does | Checks wallet addresses and direct counterparties against sanctions lists and known address labels. |
| How to use it | Run the Python desktop application or local REST API. Choose a network and enter a public wallet address. |
| Cost | Free, Apache-2.0 software. External API quotas and third-party data terms apply. |
| Account required | No application account. EVM transfer history requires an Etherscan or Alchemy key. |
| Data handling | Reports and labels are stored locally. External indexers receive addresses queried for transfer history. |
| Maintainer | [randomfish-svg](https://github.com/randomfish-svg) |
| Use in reporting | Identify potential links for follow-up and check the listed sources and transaction evidence. |

### How to check a wallet

1. Follow the [quick start](https://github.com/randomfish-svg/Open-Blockchain-AML#quick-start). Allow time for the signed wallet labels and sanctions lists to download.
2. In **AML Check**, select **Wallet Check**, choose a network and enter the public address. The quick start includes an Ethereum example that can be checked without a key while the address is listed by OFAC.
3. Review the matching sources and any history limitations. A direct sanctions match skips the transfer lookup.
4. To explore connections, open **Graph Intelligence** and search for the address. Double-click a counterparty to expand its connections.

### Interpreting a result

A cluster label is an attribution estimate. A match involving a counterparty does not establish that the address under review is itself sanctioned. A shared Bitcoin transaction with several inputs may not reveal which input funded a particular output.

The [network table](https://github.com/randomfish-svg/Open-Blockchain-AML#networks) explains which transfers are covered. Review the [data sources and usage terms](https://github.com/randomfish-svg/Open-Blockchain-AML#sanctions-updates) before deploying the tool.
