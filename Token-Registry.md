# Token Registry

Tokens can be registered and unregistered by
- The contract owner
- An authorized contract
- An authorized user

#### Contract owner
- Can authorize and deauthorize contracts and users
- Can register any token
- Can unregister any token (even when the token was registered by someone else)
- *Can unregister all tokens registered by a specific contract or user

#### Registered contract
- Can register any new token issued by this contract as long as the symbol is not used. The registration of newly mint token is by invoking a public method of our TokenRegistry from the parent contract.
- *Can not unregister any token

#### Registered user
- Can register any token
- *Can not unregister any token

## Behavior after the contract owner deauthorizes a contract/user
The contract/user could have registered lots of tokens, so we cannot directly remove all tokens registered by that user/contract (we would have to loop over a list of tokens that could be very large, which could mean we hit the max gas limit while removing all tokens). We have a couple of options:
- **Option 1**: When verifying if a token is registered we check if the address that registered the token is still authorized. Only tokens that were registered by actively authorized addresses are valid. This means that deauthorizing an address immediately invalidates all tokens registered by that address (but the token data is still stored in the contract and is not completely removed like when the token is unregistered).
- **Option 2**: After deauthorizing the contract/user the contract owner is also responsible for unregistering its tokens (if he chooses to do so).
- ...

## Difference between authorized contracts and authorized users
It seems like both will work the same way, so there is no need to differentiate between the two. A single list of authorized addresses seems to be enough.