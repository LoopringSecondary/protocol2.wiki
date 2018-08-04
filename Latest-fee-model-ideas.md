# Latest fee model ideas

## Kyber integration

Current ideas depend heavily on a [Kyber](https://github.com/KyberNetwork/smart-contracts) integration which allows us to
- market buy LRC using other tokens at current market prices
- query the conversion rate between LRC and other tokens at current market prices

We are limited by the tokens Kyber supports for this.

## Default fee model using LRC exclusively for fee payments

All fees need to be payed in LRC and holding LRC will give a 50% discount on trading fees. This is achieved as follows. Let's say the order specifies it wants to pay 100 LRC. First we check if the order can pay the complete 100 LRC. If he has all 100 LRC necessary for the payment, the miner/wallet is payed 100 LRC. If the order cannot pay the complete 100 LRC we will market buy double the LRC amount needed using Kyber (so in this case 200 LRC will be bought). 50% of the bought LRC is burned and 50% is send to the miner/wallet.
The token used to buy LRC is (from top to bottom):
1. WETH
2. tokenS (if the WETH balance is not sufficient)
3. tokenB (if tokenS is not supported by Kyber)

If none of the above can produce the needed amount of LRC, the ring cannot be settled.

Miners and wallets should both configure the percentage part of the fees they want. The total fee percentage will of course need to stay below 100%, otherwise the miner will not want to mine the orders.

## Ideas for allowing fee payments in non-LRC tokens

We want the fee model to be as flexible as possible to allow as many use cases as possible. For this we would need fee payments in tokens other than LRC.

### An additional mode allowing payments in non-LRC tokens for all fee recipients

We can allow non-LRC fee payments by allowing the fee recipient to burn 50% of the fees he gets in non-LRC in tokens in LRC. In this case, the order itself does not need to buy double the LRC and burn half.

The miner could decide which mode he wants to use.

### Allow wallets to be payed in non-LRC tokens

We could still force miners to be payed in LRC, but allow more flexibility with fee payments to wallet. Wallets could be payed in a combination of the following:

1) a percentage of tokenS (pre-trading)
2) a percentage of tokenB (post-trading)
3) an LRC fee percentage (P)

Miners don't need to specify their fee-split percentage in this case. By mining the ring they accept a fee payment of (1-P) of the total LRC fee.

Currently, in many cases the miners are also the wallets. So this mode could be used for all fee payments making LRC less important.

### Flexible fee payments with P2P trades

A P2P trade is when the miner is also one of the owners of an order in the ring. In this case we could allow even more fee payments options for the wallet.

## Example use case: ICO

Here the ICO platform is the wallet and the ICO participant is the miner because he submits its own order. In this case the ICO platform wants 100% of all fees, so the miner (the ICO participant) will be okay with getting 0%.

This use case falls under the special case of P2P trades.

## Fee payment options example

If two users trade such that A gives B 100X and B gives A 10Y, a 1% fee can be payed as follows:
1) A gives B 99X and receives 10Y (miner gets 1X from B)
2) A gives B 100X and receives 9.9Y (miner gets 0.1 Y from A)
3) A gives B 99X and receive 9.9Y (miner gets 1X from A)
4) A gives B 99X and receives 9.9Y (miner gets 0.1 Y from B)

1 and 2 are post-trading. 3 and 4 are pre-trading.