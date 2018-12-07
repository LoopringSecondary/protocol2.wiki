# Introduction

This page examines 2nd layer scaling solutions on Ethereum to both increase the throughput of the protocol as well as hopefully decreasing the cost of settling.

**Note that some of the solutions given below are still actively being researched!** So while they would work in theory, we could still run into problems when actually trying to use them.

We first introduce some concepts before trying to use 2nd layer technology to scale a basic version of the protocol.

**None of the solutions below need Ethereum updates and could be used today!**

## Current capacity of the Ethereum blockchain

```
Ethereum block limit: 8.000.000 gas
Ethereum block time: 15 seconds
Ethereum transaction cost: 21.000 gas (fixed transaction cost) + ~15.000 gas for a direct call to an ERC20 transfer
```

-> Ethereum throughput: ~15 transactions / second

## Calldata cost

Cost of some data types:

- A hash: 32*68 = 2176 gas
- An address: 20*68 = 1360 gas
- Numbers in a uint256: in general, these will contain a lot of zeros. Let's say on average 6 non-zero bytes: 6 * 68 + 26 * 4 = 512 gas

By sending data in the calldata it is available on-chain and is thus guaranteed available publicly. We do not need to log it in events. Using Ethereum for data availability makes things simpler and is quite scalable, especially with [sharded Ethereum](https://ethresear.ch/t/on-chain-scaling-to-potentially-500-tx-sec-through-mass-tx-validation/3477/23) in the future.

## ZK-SNARK/ZK-STARK

SNARKs allow us to cheaply verify if some logic was correctly calculated in a way that is cheap to verify and is succinct (i.e. the proof size is small). Generating the proof however can be very computationally expensive for non-trivial programs.

Verifying a ZK-SNARK on-chain costs about **600.000 gas**, no matter the complexity of the calculations that are verified (it does depend on the number of public inputs, but we can work around this by hashing all inputs to a single input, though this can increase the complexity of the proof generation).

Good:
- Fixed cost on-chain no matter the complexity of the calculations
- Order data can be hidden from the public. We don't need to send the complete order data on-chain, we only need to send data we want or need available publicly (essentially using the Ethereum blockchain as a data provider). So if a DEX doesn't want to share its orders with other DEXs the DEX simply doesn't share the order data with anyone else off-chain. The ZK-SNARK proofs the order was correctly settled.

Bad:
- Generating the proof is dependent on the complexity of the calculations and is expensive to generate. How expensive it is remains to be seen, but we can assume it is currently expensive for non-trivial programs (think hours for complex problems).
- The proof is generated for a specific input that cannot be changed without regenerating the proof. For example, if we calculate order fill amounts for a ring in a SNARK that order fill amount cannot be updated between the start of the generation of the proof and the validation on-chain. This is especially a problem when all data is stored in a single merkle tree.

Some protocols try to work around the big cost of generating ZK-SNARK proofs for every state update on-chain by using a challenge system. Validators can challenge a state update from the operator. Operators can proof the state change was valid by submitting the ZK-SNARK proof. Note that this challenge system isn't possible when directly doing on-chain state updates like token transfers, because these cannot always be reverted.

### ZK-SNARK vs ZK-STARK

|                      | ZK-SNARK            | ZK-STARK     |
| -------------------- | ------------------- | ------------
| Proving time         | Currently slow      | Fast (~100x slower than solving the problem)
| Proof size           | Small (~300 bytes)  | Large (~50 KB to 150KB)
| Trusted setup needed | Yes                 | No
| Usable today in EVM  | Yes                 | No


Links:
1. https://media.consensys.net/introduction-to-zksnarks-with-examples-3283b554fc3b
2. https://medium.com/@VitalikButerin/quadratic-arithmetic-programs-from-zero-to-hero-f6d558cea649
3. https://blog.ethereum.org/2016/12/05/zksnarks-in-a-nutshell/
4. State of the STARK: https://www.youtube.com/watch?v=JecQh9wGFU8

## Storing state using merkle roots

Instead of storing all data on-chain we only store the merkle root of the data. This of course makes it a lot cheaper to store state like fill amounts for every order.

Good:
- A lot of data can be 'stored' on-chain in a single bytes32 field. Multiple state transitions can be batched together in a single merkle root update

Bad:
- Updating the merkle root needs to be done sequentially. This means that if we expect the merkle root to be updated frequently by different parties, we need to have a single operator that actually submits everything to the blockchain. This is not a problem when the merkle root is only updated very few times (like with the auction model in dFusion).
- Depending on what data is actually stored inside the merkle tree we could have data availability issues. For example, if we store user balances inside the merkle tree users need to have enough data (made available either on-chain or off-chain) to actually withdraw their balances.

### Storing state in multiple merkle trees for different DEXs?

A possible solution for stand-alone DEXs could be to store their own merkle tree for state. An order would contain the address of a contract that contains its state (trading history, balances, ...). This way every DEX can operate its own operator and submit orders independently. Sharing orders between DEXs would not be easily possible if this is enabled for the order. It would mainly be for orders the DEX doesn't want to share anyway.

## RSA accumulators

RSA accumulators are kind of the same as merkle trees as they can be used to compress data in a single fixed size root element, but they have some different properties that could be very useful. The main property I especially like is the ability to update the accumulator without having to know the old value. A possible use case would be cancelling orders completely on-chain. Anyone can cancel orders without running into the issue where the merkle tree was already updated by someone else making the state change that was sent invalid. Multiple additions can also be batched in a single update so we would be able to support cancelling an unlimited number of orders in a single update without using a ZK-SNARK proof.

Good:
- Stateless updates are possible
- Batching of updates possible

Bad:
- Needs a special hash function that hashes to primes
- Pretty new and unknown if everything works nicely within the limitations of Ethereum

Some experiments are needed to see if this is actually feasible.

Links:
1. https://ethresear.ch/t/rsa-accumulators-for-plasma-cash-history-reduction/3739
2. https://www.youtube.com/watch?v=IMzLa9B1_3E&t=3521s

## Plasma

Plasma is what can currently be used in side-chains on Ethereum. While it's a very well performing 2nd layer scalability technology, it does have some some drawbacks:
- Validators are needed that check if the state is correctly updated. Without validators the operator can do incorrect state transitions and funds can be stolen.
- If fraud is detected by the operator, the user has only a limited time to come online and withdraw his funds, otherwise he risks losing funds
- Long withdrawal times

Links:
1. https://www.learnplasma.org/en/learn/

# Case studies

Here we compare a limited number of potential setups. 

To make things easier we only look at the basic functionality for trading. Not all features of Loopring 2.0 are guaranteed to work with all proposals below.

## Loopring 2.0

### Gas cost

For Loopring 2.0 we have accurate gas measurements. For a single ring with 2 orders the gas cost is about 300.000 gas so about 150.000 gas / order. Of course, submitting multiple rings at once allows for additional savings.

Here's a rough overview of the gas cost per order

- 2 ERC20 transfers: ~40.000 gas / order
- sending order data in calldata: ~20.000 gas / order
- updating filled amount for trading history: 20.000 gas / order (when going from zero -> non-zero, otherwise it's only 5.000 gas)
- updating fee balances (split between wallet/miner/burnrate): ~15.000 gas / order
- deserializing orders / setting up rings: ~10.000 gas / order
- order signature validation: ~5.000 gas / order
- order dual author signature validation: ~5.000 gas / order
- balance checking: ~5.000 gas / order

### Throughput

8.000.000 / 150.000 = 53 orders / block = **~3.5 orders / second**

## Wallet to wallet trading with ZK-SNARKs

Here we still do the token transfers on-chain to allow wallet to wallet trading, but all logic is done off-chain. On-chain we only do the validation using ZK-SNARK. Trading history data and fee balances are stored using a merkle tree on-chain.

### Gas cost

#### ZK-SNARK verification

Fixed cost of 600.000 gas + 40.000 gas / public input. We can limit the number of public inputs to 1 or 2.

#### ERC20 token transfers

To allow this we still need to do the token transfers on-chain, which is expensive (~20.000 gas for every ERC20 transfer). Because they happen on-chain we also need to send all transfer data in the calldata which is also quite expensive. We also have no guarantees about account balances so before spending a lot of gas on token transfers and ZK-SNARK proof verifications we should check the available balances to see if the transfers will succeed.

Calldata cost per order, assuming 2 ERC20 transfers for every order, a transfer needs (token, from, to, amount):

calldataCost(order) = calldataCost(2 * transferData) = 2 * (3 * 1360 + 512) = 9148 gas

And of course the token transfers itself:

calldataCost(order) = calldataCost(2 * transfer) = 2 * 20.000 = 40.000 gas

This data can probably be compressed significantly.

#### Trading history data availability

If we want to make the trade history easily available we need to send (orderHash, orderFilledAmount) in the calldata:

calldataCost(order) = 2176 + 512 = 2688 gas

Note that sharing the trade history is not needed if the DEX doesn't share its orders with anyone else and keeps its own merkle tree for trading.

#### Fee balances data availability

We need to send the token and up to three possible fee recipients and amounts:

calldataCost(order) = 1360 + 3 * (1360 + 512) = 6976 gas

#### Total

We find the total gas cost for every order to be about ~60.000 gas.

### Throughput

So in the worst case with no data reusability and no transactions that can be combined between the different orders:

(8.000.000 - 640.000) / 60.000 = 122 orders / block = **~9 orders / second**

In practice the throughput will be higher because we can reuse/compress the data between all the token transfers like we currently do for the submitRings data.

Note that checking the ZK-SNARK immediately here is essential. In some implementations no direct validation is done when updating the merkle root and validators are used that can submit proofs that the merkle root was not correctly updated. We cannot do this here because the token transfers are done immediately.

### Conclusion

Good:
- Wallet to wallet
- Better throughput, but still heavily limited by Ethereum
- As safe as doing everything on-chain
- Works for ERC20 and security tokens

Bad:
- Limited scalability improvement
- Single operator required for sequential updates to the merkle tree in the smart contract
- ZK-SNARK proof generation takes time and money

## Plasma like trading with on-chain data availability

The main cost of the solution above is the ERC20 transfers. In this solution we don't do the token transfers anymore on-chain. Users deposit/withdraw tokens to and from the contract. User balances are stored in a merkle tree so no need for expensive external calls and multiple state updates inside the ERC20 contracts. A single merkle root update is all that is needed.

### Gas cost

We have eliminated the need to do the ERC20 transfers so we don't need to send the transfer data to the contract. 

This opens up a couple of possibilities. Because no state is directly updated on-chain we don't really need the ZK-SNARK proof immediately. It could be submitted afterwards after a maximum X number of blocks so that the proof generation can happen in parallel. Or we could work with a challenge system where the proof is only validated on-chain when someone requests it. The bad thing about this is that all data of the orders needs to be available (either on-chain or off-chain) so the validators can actually do the validation. If it's only available off-chain there is the [data availability problem](https://github.com/ethereum/research/wiki/A-note-on-data-availability-and-erasure-coding).

Let's say we still want to ensure trading history data availability and balance data availability on-chain and directly verify the logic with the ZK-SNARK proof.

#### Balance data availability

In general, for every order we update buyer and seller balances for a token. We also update the balance of the order owner in fee balance and up to 3 fee recipients. The miner and burnrate address is always the same for every order to we don't need to send it for every order.

calldataCost(order) = (1360 + 2 * (1360 + 512)) + (1360 + 1360 + 4 * (512)) = 9872

#### Total

We find the total gas cost for every order to be 2688 + 9872 = ~12.000 gas.

### Throughput

So in the worst case with no data reusability and no transactions that can be combined between the different orders:

(8.000.000 - 640.000) / 12.000 = 613 orders / block = **~40 orders / second**

### Conclusion

Good:
- Pretty good throughput
- As safe as doing everything on-chain
- Works for ERC20

Bad:
- Still non-custodial, but not wallet to wallet
- Probably doesn't work for security tokens because they may not be disposible to the DEX contract.
- Scalability limited by on-chain data
- ZK-SNARK proof generation takes time and money

## Plasma like trading with off-chain data availability

Using ZK-SNARKs we have proof that the state transition is valid, so we are guaranteed orders are correctly filled and the state is correctly updated. However, we don't have any guarantee on data availability so the operator could choose not to make the necessary data available for withdrawals. In that case there could be mechanism to revert the state updates until it's proven all necessary data is available.

This could potentially give CEX like behavior and performance, with some risk that some trades can be reverted. The ZK-SNARK still validates all settlement of orders and the operator has no way of stealing funds. 

### Gas cost

The gas cost is simple: a fixed cost of validating the ZK-SNARK no matter the number of orders. On-chain we could process an unlimited number of orders in a single state update.

### Throughput

We are limited off-chain in how complex we can make the ZK-SNARK proof until it gets too complicated to do in a reasonable time on available hardware. It's very possible that this is already the case with a low number of orders / second.

### Conclusion

Good:
- Throughput only limited by off-chain compute power
- Works for ERC20

Bad:
- Still non-custodial, but not wallet to wallet
- Probably doesn't work for security tokens because they may not be disposable to the DEX contract.
- Problems (though not critical) when data isn't shared off-chain by the operator
- Scalability limited by ZK-SNARK proof generation, which is currently a big unknown how costly it will be

## Many, many more use cases are possible

- We could enable both the plasma like trading + direct ERC20 token transfers on-chain. Depending on the balances of the user and the order settings the token transfer method could be chosen. 
- We could move only select logic to the ZK-SNARK proof like order/signature validation. This way we don't need to send signature data on-chain and we don't have to verify the signatures in the smart contract. But ring fill amounts could still be calculated dynamically on-chain. This would also limit the complexity of the proof generation.
- ...

## New opportunities

Once we've got the infrastructure in place to do transactions with high throughput, we could reuse the infrastructure to do some things quite similar to what we do for trading, with a similar fee model:
- Subscription service: These would be 'orders' that simply pay out some amount in a token to someone and could be reused every month/week/... until cancelled.
- Micro payments: Allows someone to send tokens to someone without having to pay gas fees and for a much smaller cost. A fee could be paid in any token the operator accepts.
- ...

# Links

1. Ethereum research forum:
https://ethresear.ch/
2. Plasma World Map:
https://ethresear.ch/t/plasma-world-map-the-hitchhiker-s-guide-to-the-plasma/4333
3. Transaction batching using ZK-SNARKS with on-chain data availability
https://ethresear.ch/t/on-chain-scaling-to-potentially-500-tx-sec-through-mass-tx-validation/3477
4. Transaction batching using ZK-SNARKS with off-chain data availability
https://ethresear.ch/t/roll-up-roll-back-snark-side-chain-17000-tps/3675
5. Auction DEX with ZK-SNARK proofs:
https://ethresear.ch/t/building-a-decentralized-exchange-using-snarks/3928
6. Plasma DEX with fraud proofs:
https://ethresear.ch/t/gluon-plasma-full-spec-for-non-custodial-exchanges/3931