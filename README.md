# Flisk Wallet

Flisk money, for Flisk's own services. Everyone in Flisk Platform gets $100 of it.

> **Not built yet.** The design is [flisk-sh/connectors ADR 0177](https://github.com/flisk-sh/connectors/blob/main/docs/adr/0177-usage-and-wallet.md), and it is a proposal. Nobody has a balance yet.

## What it will do

- Give each GitHub account $100 of Flisk money, once.
- Hold the most that an answer can cost before it runs, take what was really used, and give back the rest.
- Write a line for each change and never edit one, so the balance can always be checked.
- Refuse when there is not enough, before anything runs.

Flisk money is not cash. It cannot be paid out, given to somebody else or used for another company's bill.

What was used is counted by [Flisk Usage](https://github.com/flisk-sh/usage).

## License

[MIT](LICENSE)
