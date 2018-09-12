# Serialization format idea

This is how data could be stored in the transaction data. Could be done manually or with a compiler as proposed [here](serialization.md).

## Requirements

- Reduce the gas cost of the transaction data AND the decompression. 
- Maintain backward compatibility

## Transaction data gas cost

It's important to note that that gas cost of transaction data not only depends on the size, but also on the content. From the yellow paper:
- 4 gas is paid for every zero byte of data or code for a transaction
- 68 gas is paid for every non-zero byte of data or code for a transaction

For every non-zero byte, we can send 17 zero bytes. It's important to keep this in mind.

## Proposal

In its most general form, we split the data in 2 parts:
- An (unstructured) blob of data
- Structured data with offsets in this blob of data

Let's take the order data as an example:

```
struct Order {
    // required fields
    address   owner;
    address   tokenS;
    uint      amountS;
    uint      amountB;
    uint      validSince;
    Spendable tokenSpendableS;
    Spendable tokenSpendableFee;
    
    // optional fields
    address   dualAuthAddr;
    address   broker;
    Spendable brokerSpendableS;
    Spendable brokerSpendableFee;
    address   orderInterceptor;
    address   wallet;
    uint      validUntil;
    bytes     sig;
    bytes     dualAuthSig;
    bool      allOrNone;
    address   feeToken;
    uint      feeAmount;
    uint16    feePercentage;
    int16     waiveFeePercentage;
    uint16    tokenSFeePercentage;
    uint16    tokenBFeePercentage;
    address   tokenRecipient;
    uint16    walletSplitPercentage;
}
```

Instead of serializing everything in-place, we store all UNIQUE data somewhere in the binary blob. The order data is replaced with the offset to the location in the binary blob:

```
struct OrderTable {
    uint16    owner;
    uint16    tokenS;
    uint16    amountS;
    uint16    amountB;
    uint16    validSince;
    uint16    tokenSpendableS;
    uint16    tokenSpendableFee;
    uint16    dualAuthAddr;
    uint16    broker;
    uint16    brokerSpendableS;
    uint16    brokerSpendableFee;
    uint16    orderInterceptor;
    uint16    wallet;
    uint16    validUntil;
    uint16    sig;
    uint16    dualAuthSig;
    uint16    allOrNone;
    uint16    feeToken;
    uint16    feeAmount;
    uint16    feePercentage;
    uint16    waiveFeePercentage;
    uint16    tokenSFeePercentage;
    uint16    tokenBFeePercentage;
    uint16    tokenRecipient;
    uint16    walletSplitPercentage;

    // New members are added at the end of the list to maintain backward compatibility
}
```

- We always send complete tables of all members.
- Default values have an offset of 0.
- Members are identified by their location in the table, not by a serialized ID.
- Data that can fit in a uint16 can be stored directly in the table.

This gives us quite a bit of flexibility.

### Reuse data between orders

There's a very good chance some data is the same in different orders:
- Wallet
- FeeToken / TokenS
- Dual author address and signature
- ...

By storing offsets we can easily reuse data by storing the same offset in the table for multiple members.
I have done some optimizations that XOR'd values together which could turn some data in zeros if it was the same, but this method is quite limited because you're limited with the order the data is XOR'd together. Storing an offset is a bit more expensive, but can work in a lot more scenarios.

###  Random access to order data

By having tables of fixed length for the orders, we do not need to deserialize all data to extract the members we want. We know where the offset of a certain member is and we can easily extract the data from the binary blob. For simple contracts that just need to check a couple of members of the orders this would be very efficient.

### Backward compatibility

We store how large the order table is in the transaction data. If new members are added in a new version, the table is larger for newer orders, but old tables still work and they would use the default values for those new members.

We also need to make sure order hashes are kept the same. I think we should be able to do this by only hashing non-default values. We could also store a version in the transaction data and hash the order data based on the given version.

### Why always send complete tables with zero values for defaults
- The locations of the offsets are at fixed locations so we don't need to find it by searching for the correct member ID or something
- Zero bytes are cheap. In general, sending an ID for the member would be more expensive than simply sending a couple of zero bytes.

## Some structure in the binary blob could be useful

Instead of storing offsets to a completely structureless binary blob, we could segment the data in a way that is also useful for doing things efficiently in the code.

### Dedicated lists for tokens and addresses
We could store the tokens and addresses in separate lists in the data blob. In the order tables we would then store the indices in those arrays, instead of offsets to arbitrary locations in the data. The array indices could then act as a sort of key in a map, which allows us to emulate a mapping like feeBalance[token][address]. This mapping could be used to batch all fee payments over all rings efficiently. 

### Dedicated list for dual authoring

All dual author addresses need to check against the same miner hash. This verification is pretty expensive. If we have a unique list of all dual author addresses (and corresponding signatures) we can efficiently run over this list to verify all orders, without having to do any comparisons to detect duplicates in the smart contracts.

### ...



