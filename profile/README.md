# Bitcoin-ZKA

**Protect your data the same way you protect your Bitcoin.**

Bitcoin gave self-custody for money. We are doing the same thing for everything around it. Accounting, personal finance, business connections to your wallet. Open-source software so any builder can serve users without ever seeing their data.

## Why we exist

Bitcoin businesses today force users to hand over their entire financial history just to get started. KYC, screen-scraping, server-side balances, third-party aggregators reading every transaction. The open monetary network ends the moment you try to use it for anything practical.

We think that is a structural problem, not a UX problem. The fix is software where:

- privacy is the default, not the upgrade
- the server cannot read what it does not need to read
- anyone can audit, fork, and build on what we ship

## What we build

Three open-source libraries (more later), all Apache-2.0:

| Library | What it does, plainly | Status |
|---|---|---|
| **bitcoin-connector** | The pipes that let a Bitcoin app see a user's wallet without ever holding the keys or watching transactions on the server. | In development |
| **zka-accounting** | Double-entry bookkeeping where the company running the books cannot read them. End-to-end encrypted ledger. | In development |
| **zka-personal-finance** | A personal finance tracker (think Monarch or Mint), but the service cannot see your balances, accounts, or transactions. | In development |

Each library will ship with a problem statement, a design sketch, a threat model, and reference implementations.

## Get involved

- **Cryptographic engineers.** We are looking for collaborators on protocol design and implementation review. Open an issue on any repo or reach out.
- **Bitcoin builders.** The libraries are designed to drop into existing products. Tell us what is missing.
- **Researchers and reviewers.** All designs will be public. Tear them apart. We would rather hear it now than later.

## Contact

Open an issue on any repo or follow [@morningrevo](https://twitter.com/morningrevo).

## License

All Bitcoin-ZKA libraries are released under the Apache License 2.0.
