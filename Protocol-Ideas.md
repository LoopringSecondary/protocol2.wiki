List of ideas for the next protocol release.


## Scalability

Very important. See [[Scaling Loopring|Scaling-Loopring]] for some ideas.


## Easy trading from smart contracts

It would be useful (and people have asked us about this) to be able to trade using Loopring from inside a smart contract. `submitRings` has a very specific encoding which normal users shouldn't have to deal with. Some other modifications to the protocol may be needed as well (order signature doesn't need to be checked when submitted by msg.sender, ...).


## Allow ETH as payment for tx.origin

We can allow paying in ETH for the tx.origin. So for example, in a P2P scenario someone could buy LRC using ETH without first having to convert to WETH and approving the Loopring contract. So instead of a potential 2-3 transactions only a single transaction is needed. I think it could make some scenario's Loopring can be used in more user friendly.


## Order sharing without front-running risks (for a fee?)

Currently front-running is solved using dual-authoring. Order sharing is possible when sharing the dual author key in some way off-chain.

Maybe we can implement some on-chain method for this that could potentially ask for an additional fee for using the order. Some ideas (that may or may not work):
- SNARKs/STARKs can also be used for this. They can hide the order data when settling orders on-chain. Only people with the order data off-chain can settle them. But because of the high cost to verify a SNARK/STARK (600.000 gas) it doesn't make sense when the SNARK/STARK is only used for this. For open orderbooks there is still a problem however. The fill amounts of the settled orders should be publicly available for everyone, so if everyone has the order data they can easily know what order is being settled by inspecting the order hash that is sent to the smart contract to update the on-chain filled amount value.
- Allow an order to be used without a valid dual author signature in a way that never benefits the miner. For example, if the order needs a valid signature but none is given than the miner fee for the order goes completely to the wallet.
- If we need a single operator that does all communication with the Loopring contract (could be needed for a 2nd layer scaling solution), all orders need to pass through this operator. This operator could also function as a 'Trade Execution Coordinator' (TEC) which should be able to enforce the correct order of all the rings that are submitted (in a trustless way, more research needed in how to do this exactly). This TEC could also be responsible for cancelling orders so that these are also processed at the correct time.

Links:
1. https://blog.0xproject.com/front-running-griefing-and-the-perils-of-virtual-settlement-part-2-921b00109e21


## Subscription service

These would use 'orders' that simply pay out some amount in a token to someone and could be reused every month/week/... until cancelled or a fixed period has expired. With a simple API that can check if the user has paid for this subscription period this could be a simple yet useful addition to the protocol.


## Privacy features

There are ways to hide some (or maybe even all) information about a trade from the public. Because the balances in ERC20 tokens are public there are some limitations and dangers to actually keep the outcome of a trade private even if the actual trade doesn't leak any information. Nevertheless, this could be an interesting feature.

Links:
1. https://medium.com/aztec-protocol/confidential-transactions-have-arrived-a-dive-into-the-aztec-protocol-a1794c00c009
2. https://github.com/barryWhiteHat/miximus


## Support non-fungible tokens (ERC721)

Next to ERC20 this seems to be the most used token standard today. Could be interesting to add support for this in the protocol.


## Add support for 0x orders

Allow cross-trading of Loopring and (open orderbook) 0x orders to increase liquidity.


## Governance functionality for LRC token holders

Implement the planned protocol governance for some of the protocol parameters.


## LRC locking for burn rate reduction

As was implemented in Loopring 2.0, but was removed for gas savings and because more testing was needed to simulate the behavior.


## Interceptors

As planned for 2.0. However, interceptors could limit the scalability we can achieve in the protocol depending on how we do it (i.e. a onTokenSpent callback to an external contract cannot be done inside a SNARK/STARK and needs to happen on-chain (or in the side-chain)).






 



