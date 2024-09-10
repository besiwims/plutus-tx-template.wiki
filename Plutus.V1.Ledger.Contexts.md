![image](https://github.com/user-attachments/assets/c87c28f7-b9c4-4da4-b66f-4d942e823540)

The `Plutus.V1.Ledger.Contexts` module in the Plutus framework provides types and functions to access information about the current transaction and script context in which a Plutus smart contract is executing. This module is essential for writing Plutus validator scripts because it allows the contract to check the conditions of the transaction.

Here’s a breakdown of the key components of this module:

### 1. **Pending Transactions and Related Types**
   These types describe the data structures that are used to represent parts of a transaction.

   - **`TxInfo(..)`**: This type contains all the information about the transaction that the validator script can access. It includes inputs, outputs, fee, datums, signatures, and more.
   - **`ScriptContext(..)`**: Represents the context in which the script is being executed. It contains the `TxInfo` and the `ScriptPurpose`, which describes the purpose of the script.
   - **`ScriptPurpose(..)`**: Describes why a script is being run. It could be to validate a spending transaction or for minting/burning tokens.
   - **`TxId(..)`**: Represents the ID (hash) of a transaction.
   - **`TxOut(..)`**: Represents a transaction output, including the address, value, and any datum associated with the output.
   - **`TxOutRef(..)`**: A reference to a specific transaction output, composed of a `TxId` and an output index.
   - **`TxInInfo(..)`**: Represents information about a transaction input, including the `TxOutRef` it spends and the actual `TxOut` it references.

### 2. **Helper Functions for Transaction Data**
   These functions help access and interpret transaction data.

   - **`findOwnInput`**: Finds the input that is being spent by the currently running script.
   - **`findDatum`**: Looks up a datum in the transaction using its hash.
   - **`findDatumHash`**: Retrieves the hash of a specific datum in the transaction.
   - **`findTxInByTxOutRef`**: Finds a transaction input that spends a specific transaction output.
   - **`findContinuingOutputs`**: Finds outputs that are associated with the currently executing script (continuing outputs).
   - **`getContinuingOutputs`**: Retrieves the actual continuing outputs from the current transaction.

### 3. **Validator Functions**
   These functions are commonly used in validator scripts to validate different conditions about the transaction.

   - **`pubKeyOutput`**: Checks if a transaction output belongs to a given public key.
   - **`scriptOutputsAt`**: Retrieves the outputs that belong to a specific script.
   - **`pubKeyOutputsAt`**: Retrieves the outputs that belong to a specific public key.
   - **`valueLockedBy`**: Checks the total value locked by a script.
   - **`valuePaidTo`**: Retrieves the value paid to a specific public key in the transaction.
   - **`spendsOutput`**: Checks if a transaction spends a specific output.
   - **`txSignedBy`**: Checks if a transaction is signed by a given public key.
   - **`valueSpent`**: Returns the total value that has been spent by the transaction.
   - **`valueProduced`**: Returns the total value produced by the transaction.
   - **`ownCurrencySymbol`**: Retrieves the currency symbol of the token that the script is dealing with.
   - **`ownHashes`**: Retrieves the hashes associated with the currently executing script.
   - **`ownHash`**: Retrieves the specific hash of the currently executing script.
   - **`fromSymbol`**: Converts a currency symbol into its on-chain representation.

### How It’s Used:
In Plutus smart contracts, the `ScriptContext` and `TxInfo` are fundamental when writing validator scripts. These structures and functions allow smart contracts to verify whether the transaction meets certain conditions, such as whether it is signed by the right person, whether the correct amount of funds are sent, or whether a specific output is being spent.

For example, a typical validator script might:
- Use `txSignedBy` to check if the transaction is signed by a required public key.
- Use `findOwnInput` to locate the specific input that is being validated.
- Use `valuePaidTo` to ensure that a certain amount of funds is sent to a particular address.

Here are some examples demonstrating how to use key functions from the `Plutus.V1.Ledger.Contexts` module in Plutus smart contracts.

### Example 1: Verify Transaction Signed by a Specific Public Key
In this example, we verify whether a transaction is signed by a specific public key. We use the `txSignedBy` function to check if the public key is among the signatories of the transaction.

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE TemplateHaskell #-}

module VerifySignature where

import Plutus.V1.Ledger.Contexts (txSignedBy, ScriptContext, TxInfo, scriptContextTxInfo)
import Plutus.V2.Ledger.Api (PubKeyHash)
import PlutusTx.Prelude (Bool, traceIfFalse)

-- Validator function: checks if a transaction is signed by a specific public key
signedByValidator :: PubKeyHash -> () -> () -> ScriptContext -> Bool
signedByValidator requiredPubKey _ _ ctx = 
    let
        txInfo :: TxInfo
        txInfo = scriptContextTxInfo ctx
    in
        traceIfFalse "Transaction not signed by required public key" $ txSignedBy txInfo requiredPubKey
```

In this script:
- We take a `PubKeyHash` (`requiredPubKey`) as input, representing the public key that must have signed the transaction.
- The function `txSignedBy` checks if the transaction in the `ScriptContext` was signed by the required public key.
- If the public key is not among the signatories, the contract fails with an error message.

### Example 2: Check the Value Paid to a Specific Address
This example demonstrates checking the total value sent to a specific address using the `valuePaidTo` function.

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE TemplateHaskell #-}

module ValuePaidTo where

import Plutus.V1.Ledger.Contexts (valuePaidTo, ScriptContext, scriptContextTxInfo)
import Plutus.V2.Ledger.Api (Address, Value)
import PlutusTx.Prelude (Bool, traceIfFalse, (>=))

-- Validator function: checks if a specific value is paid to an address
paidToAddressValidator :: Address -> Value -> () -> () -> ScriptContext -> Bool
paidToAddressValidator recipientAddr requiredValue _ _ ctx =
    let
        txInfo = scriptContextTxInfo ctx
        valuePaid = valuePaidTo txInfo recipientAddr
    in
        traceIfFalse "Not enough value paid to address" $ valuePaid >= requiredValue
```

In this script:
- We take an `Address` (`recipientAddr`) and a `Value` (`requiredValue`) as input.
- The function `valuePaidTo` checks how much value has been paid to the given address in the current transaction.
- If the value sent is less than the required amount, the contract fails.

### Example 3: Ensure an Output is Spent
This example checks if a specific output (referred to by `TxOutRef`) is spent in the transaction using `spendsOutput`.

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE TemplateHaskell #-}

module OutputSpent where

import Plutus.V1.Ledger.Contexts (spendsOutput, ScriptContext, scriptContextTxInfo)
import Plutus.V2.Ledger.Api (TxId)
import PlutusTx.Prelude (Bool, traceIfFalse)

-- Validator function: checks if a specific output is spent
outputSpentValidator :: TxId -> Integer -> () -> () -> ScriptContext -> Bool
outputSpentValidator txId outputIndex _ _ ctx =
    let
        txInfo = scriptContextTxInfo ctx
    in
        traceIfFalse "Required output not spent" $ spendsOutput txInfo txId outputIndex
```

In this script:
- We take a `TxId` and an output index as input, representing the output we expect to be spent.
- The function `spendsOutput` checks if the output with the given `TxId` and index is spent in the transaction.
- If the output is not spent, the contract fails.

### Example 4: Check Script Outputs at an Address
In this example, we retrieve all the outputs that are locked by a specific script using `scriptOutputsAt`.

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE TemplateHaskell #-}

module ScriptOutputs where

import Plutus.V1.Ledger.Contexts (scriptOutputsAt, ScriptContext, scriptContextTxInfo)
import Plutus.V2.Ledger.Api (Address, Value)
import PlutusTx.Prelude (Bool, traceIfFalse)

-- Validator function: check if at least some value is locked at a script address
valueLockedAtScript :: Address -> Value -> () -> () -> ScriptContext -> Bool
valueLockedAtScript scriptAddr minValue _ _ ctx =
    let
        txInfo = scriptContextTxInfo ctx
        outputs = scriptOutputsAt scriptAddr txInfo
        totalValue = foldMap snd outputs
    in
        traceIfFalse "Not enough value locked at script" $ totalValue >= minValue
```

In this script:
- We use `scriptOutputsAt` to get the list of outputs at the given script address (`scriptAddr`).
- The script checks if the total value locked in those outputs is at least a certain amount (`minValue`).
- If not enough value is locked, the contract fails.

### Example 5: Find the Input Being Spent by the Script
This example shows how to find the input that is being validated by the script using `findOwnInput`.

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE NoImplicitPrelude #-}
{-# LANGUAGE TemplateHaskell #-}

module FindOwnInput where

import Plutus.V1.Ledger.Contexts (findOwnInput, ScriptContext)
import Plutus.V2.Ledger.Api (TxInInfo)
import PlutusTx.Prelude (Maybe, traceIfNothing)

-- Validator function: ensure the script finds its own input
findOwnInputValidator :: () -> () -> ScriptContext -> Bool
findOwnInputValidator _ _ ctx =
    case findOwnInput ctx of
        Nothing -> traceIfNothing "Own input not found" Nothing
        Just _  -> True
```

In this script:
- The function `findOwnInput` retrieves the input that is being spent by the currently running script.
- If no such input is found, the contract fails.

### Conclusion
These examples showcase the practical use of functions from `Plutus.V1.Ledger.Contexts` in writing Plutus smart contracts. They demonstrate common validation tasks such as verifying signatures, checking values paid to addresses, ensuring specific outputs are spent, and more.

[Plutus.V1.Ledger.Contexts](https://doitwithlovelace.io/haddock/plutus-ledger-api/html/Plutus-V1-Ledger-Contexts.html)
