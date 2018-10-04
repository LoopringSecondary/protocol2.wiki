# Writing LRC Fee Burning Contracts - ETHSF Prize

## Introduction

In Loopring Protocol 2.0 we have introduced a [new fee model](https://medium.com/loopring-protocol/explaining-looprings-new-fee-model-b48b89a58858). One of the many changes is that a part of the fee earned by wallets and miners is reserved to burn LRC (we call this the burn rate). If the fee is paid in LRC this is straighforward, we simply burn the LRC directly. If the fee is paid in a non-LRC token however, we first have to sell the non-LRC token for LRC so the LRC can be burned.

## Task for ETHSF ($3500 in LRC for best solution)

Write a contract that sells the non-LRC tokens and burns the resulting LRC. You are free to sell the tokens in any way you like. Of course, we'd like to burn as much LRC as possible with these funds. Selling the funds should also be completely trustless. Anyone will be able to trigger the function that is used to burn the LRC.

Some ideas:
- [Kyber](https://kyber.network/)
- [DutchX](https://blog.gnosis.pm/tagged/dutchx)

## Implementation overview

As a part of the Loopring smart contracts, we have a dedicated contract holding all fees called [FeeHolder](https://github.com/Loopring/protocol2/blob/master/contracts/impl/FeeHolder.sol). Contracts can be authorized to withdraw the part of the fees that needs to be burned. It's up to these contracts to implement a way to sell the non-LRC tokens in some way for LRC. The [BurnManager](https://github.com/Loopring/protocol2/blob/master/contracts/impl/BurnManager.sol) currently can only burn LRC directly.

## Getting started

- Clone the following repositories in the same folder:

    - [The Loopring Protocol 2.0 repository](https://github.com/Loopring/protocol2).

    - [The Loopring Protocol 2.0 JavaScript simulator repository](https://github.com/Loopring/protocol2-js).

Your folder should look like this:
```
+ MyFolder
  - protocol2
  - protocol2-js
```

- Compile the loopring smart contracts.

See the [readme at the protocol 2 repository](https://github.com/Loopring/protocol2).

```
npm install
npm run compile
```

- Try to run the BurnManager tests to see if everything is working correctly.

```
npm run testrpc
npm run test -- transpiled/test/testBurnManager.js
```

- Modify burn() in TaxManager.sol
