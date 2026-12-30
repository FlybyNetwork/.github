# Flyby

Flyby gives a contract on Stellar a new block about every 10 milliseconds, for a live market, a program that pays many
times a second, or a game. Stellar holds the money and settles it.

The contract locks one of its records for a session, a fast chain beside Stellar. The record changes there, is saved on
Stellar as the app runs, and goes back to the contract when the app is done.

- **Try it:** [eleven apps](https://flyby.network/apps/) with test money, from an order book to a shooter
- **Build with it:** [the quickstart](https://flyby.network/docs/quickstart/)
- **Read the code:** [FlybyNetwork/flyby](https://github.com/FlybyNetwork/flyby)
- **Before you trust it:** [what could go wrong](https://flyby.network/security/)

It's a prototype on Stellar's testnet. Nobody has audited it, and you trust whoever runs the session.
