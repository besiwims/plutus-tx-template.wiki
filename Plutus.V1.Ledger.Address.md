
![image](https://github.com/user-attachments/assets/048e43f8-7b55-4f5a-a87a-1beb1b621348)


The `Plutus.V1.Ledger.Address` module in Plutus provides types and functions to work with **addresses** on the Cardano blockchain. An address is a way to specify where assets like ADA or tokens should be sent, and it's associated with either a public key (for regular wallet addresses) or a script (for smart contracts).

### Core Concepts

1. **Address**: The main type representing an address.
   - It's either a `PubKeyHash` (an address controlled by a public key) or a `ScriptHash` (an address controlled by a script).

2. **PubKeyHash**: Represents the hash of a public key. It's used in the case of a standard wallet address.
   
3. **ScriptHash**: Represents the hash of a Plutus script. This is used when the address is for a Plutus smart contract.

### Address Type

The `Address` type looks like this in Plutus:

```haskell
data Address = Address {
    addressCredential :: Credential,
    addressStakingCredential :: Maybe StakingCredential
}
```

- **Credential**: This can be a `PubKeyCredential` or a `ScriptCredential`.
  - `PubKeyCredential`: Associated with a wallet controlled by a private key.
  - `ScriptCredential`: Associated with a smart contract.
  
- **StakingCredential**: This is optional. It can be a way to associate an address with staking.

### Constructors

- `pubKeyHashAddress`: Takes a `PubKeyHash` and returns a `Address`.
- `scriptHashAddress`: Takes a `ScriptHash` and returns a `Address`.

### Example Usage

#### 1. Creating a Public Key Address
For an address controlled by a wallet (public key), you'd use `PubKeyHash`.

```haskell
import Plutus.V1.Ledger.Address (Address(..), pubKeyHashAddress)
import Plutus.V1.Ledger.Crypto (PubKeyHash)

-- Suppose you have a public key hash
myPubKeyHash :: PubKeyHash
myPubKeyHash = ...

-- Create a public key address
myAddress :: Address
myAddress = pubKeyHashAddress myPubKeyHash
```

#### 2. Creating a Script Address
For an address controlled by a smart contract, you'd use `ScriptHash`.

```haskell
import Plutus.V1.Ledger.Address (Address(..), scriptHashAddress)
import Plutus.V1.Ledger.Scripts (ScriptHash)

-- Suppose you have a script hash
myScriptHash :: ScriptHash
myScriptHash = ...

-- Create a script address
myScriptAddress :: Address
myScriptAddress = scriptHashAddress myScriptHash
```

#### 3. Checking the Type of Address
You might want to check if an address is controlled by a public key or a script.

```haskell
case addressCredential myAddress of
    PubKeyCredential pkh -> putStrLn "This is a public key address."
    ScriptCredential sh  -> putStrLn "This is a script address."
```

### Staking Example
To create an address with a staking credential, you could do something like this:

```haskell
import Plutus.V1.Ledger.Address (Address(..), pubKeyHashAddress)
import Plutus.V1.Ledger.Crypto (PubKeyHash)
import Plutus.V1.Ledger.Credential (StakingCredential)

myStakingCredential :: StakingCredential
myStakingCredential = ...

-- Address with staking credential
myStakingAddress :: Address
myStakingAddress = Address (PubKeyCredential myPubKeyHash) (Just myStakingCredential)
```

### Conclusion
- **Address** in Plutus can either be a regular wallet address (via `PubKeyHash`) or a script address (via `ScriptHash`).
- You can associate addresses with staking credentials.
- Functions like `pubKeyHashAddress` and `scriptHashAddress` help create these addresses.

[Plutus.V1.Ledger.Address](https://doitwithlovelace.io/haddock/plutus-ledger-api/html/src/Plutus.V1.Ledger.Address.html#Address)