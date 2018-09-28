# Use Filled as a kind of GasToken

This is inspired by [GasToken](https://gastoken.io/).

Ethereum storage works like this:
- Updating a storage variable from zero to non-zero costs 20,000 gas
- Updating a storage variable from non-zero to non-zero costs 5,000 gas
- Updating a store variable from non-zero to zero costs 5,000 gas, but the miner gets a refund of 15,000 gas for up to half of the gas used by a contract transaction.

So if orders are partially `filled` miners could 'save' up to 10,000 of gas for every `filled` they revert to zero.

## When can we do this

Orders don't live forever:
- They can get cancelled
- They can get cutoff (validSince)
- They can expire (validUntil)

If either of the above is true, we don't need the `filled` value anymore on-chain. The order cannot be used even if `filled` is zero again after it was already (partially) filled.

## How can we use this

We can allow miners to send these order hashes (and validUntil and/or validSince) together with the rings they want to mine to save gas. We can store `filled` like this for example:
```
mapping (uint => mapping (bytes32 => uint)) public filled;
filed[validUntil][orderHash]
```
or like this
```
mapping (uint => mapping (uint => mapping (bytes32 => uint))) public filled;
filed[validSince][validUntil][orderHash]
```
This way we can trust the validSince/validUntil value the miner has sent for the order without having to recalculate the complete order hash.

## Possible problems

#### The filled value is lost

While we don't need the filled value anymore on-chain, the value could still be valuable for showing trade history. With validSince/validUntil we can make it so that `filled` can only be erased after a certain amount of time has passed.

#### Gas savings work in theory, but maybe not in practice
Sending the order hash of course costs some gas: 32 * 68 gas = 2176 gas, so the theoretical savings are only ~8000 gas for every order hash and there will be some additional overhead. So the gas savings for a single `filled` revert aren't that great. Of course multiple order hashes can be sent at once.

#### Any miner can try to get the refund so all miners may try to get the refund at the same time, thus wasting gas

We could store `filled` like this
```
mapping (address => mapping (uint => mapping (bytes32 => uint))) public filled;
filed[dualAuthorAddress][validUntil][orderHash]
```
The dualAuthorAddress can only be used to get the refund if the miner mines another order with the same dual author address with a valid dual author signature. This way only miners in the trusted network of the order can get the refund.

#### Additional complexity for miners to find these orders

If miners want to use these gas savings they will have to keep track of these orders.
