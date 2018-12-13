How we can use the [Proxy](https://blog.zeppelinos.org/proxy-patterns/) pattern (unstructured storage seems to be the cleanest pattern) to make it easier to upgrade parts of the protocol. It's pretty easy to use the pattern, gas consumption increase currently unknown.

## TradeDelegate

TradeDelegate doesn't use any storage, but it is used by users for ERC20 allowances. So keeping the same contract address when updating the contract is very useful.

Two possible ways we can upgrade the contract:

### Single method

We can update `batchTransfer`. `batchTransfer` could work differently between protocol versions by checking msg.sender:
```
if (msg.sender == address(protocolV20) {
  // protocolV20 behaviour
} else if (msg.sender == address(protocolV21) {
  // protocolV21 behaviour
}
```

`batchTransfer` should take a single `bytes` input parameter to make this as easy as possible.

### New methods

Instead of updating `batchTransfer` we could add new functions that are only used in newer versions of the protocol.

## TradeHistory

We could update the logic (and even add extra storage variables) without throwing away all stored data. I think this could be very helpful.

## BurnRateTable

Stores some data, but currently not a lot so not that difficult if we would have to restore it some way in a new contract. May need updates in the future (like adding user locking of LRC, burn rate percentages may need to be updated, ...) so it could be useful to use the Proxy pattern here as well, though not really needed.

## FeeHolder 

This contract stores the fee balances and owns the fee funds. If we would upgrade the contract old funds would still be available in the old contract which is only a minor inconvenience. I would say using a Proxy here is not needed.

## OrderRegistry

Stores all registered order hashes. So could store a lot of data, but there's only a small chance the logic and data in the contract would need updating, so using a Proxy shouldn't be needed.

 