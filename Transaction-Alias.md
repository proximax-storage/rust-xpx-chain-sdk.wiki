### Address Alias Transaction

Address alias transaction is used to link an address to a namespace.

- Following parameters required:
  - **address** - The address which we want to link.
  - **namespace_id** - The namespace id which we want to link.
  - **action_type** - The type of operation `AliasLink`/`AliasUnlink`

```rust
use xpx_chain_sdk::account::Account;
use xpx_chain_sdk::alias::AliasActionType;
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::namespace::NamespaceId;
use xpx_chain_sdk::transaction::{AddressAliasTransaction, Deadline};

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let generation_hash = client.generation_hash();

    // let network_type = xpx_chain_sdk::network::PUBLIC_TEST;
    let network_type = client.network_type();

    // Deadline default 1 hour
    // let deadline = Deadline::new(1, 0, 0);
    let deadline = Deadline::default();

    let private_key: &str = "86258172F90639811F2ABD055747D1E11B55A64B68AED2CEA9A34FBD6C0BE790";

    let account = Account::from_private_key(private_key, network_type).unwrap();

    let namespace_id = NamespaceId::from_name("rust_namespace").unwrap();

    let action_type = AliasActionType::AliasLink;

    let alias_transaction = AddressAliasTransaction::new(
        deadline,
        account.address(),
        namespace_id,
        action_type,
        network_type,
    );

    if let Err(err) = &alias_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(alias_transaction.unwrap(), generation_hash);

    let sig_tx = match &sig_transaction {
        Ok(sig) => sig,
        Err(err) => panic!("{}", err),
    };

    println!("Singer: \t{}", account.public_key_string());
    println!("Hash: \t\t{}", sig_tx.get_hash());

    let response = client.transaction_api().announce(&sig_tx).await;

    match response {
        Ok(resp) => println!("{}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Mosaic Alias Transaction

Mosaic alias transaction is used to link a mosaic to a namespace.
To create Mosaic Alias transaction use **NewMosaicAliasTransaction()**.

- Following parameters required:
  - **MosaicId** - The mosaic id which we want to link.
  - **NamespaceId** - The namespace id which we want to link.
  - **AliasActionType** - The type of operation `AliasLink`/`AliasUnlink`

```go
package main


import (
    "context"
    "fmt"
    "time"
    "github.com/proximax-storage/go-xpx-catapult-sdk/sdk"
)

const (
    // Catapult-api-rest server.
    baseUrl = "http://localhost:3000"
    // Private key of some exist account
    privateKey = "3B9670B5CB19C893694FC49B461CE489BF9588BE16DBE8DC29CF06338133DEE6"
)

func main() {

    conf, err := sdk.NewConfig(context.Background(), []string{baseUrl})
    if err != nil {
        fmt.Printf("NewConfig returned error: %s", err)
        return
    }

    // Use the default http client
    client := sdk.NewClient(nil, conf)

    // Create an account from a private key
    account, err := client.NewAccountFromPrivateKey(privateKey)
    if err != nil {
        fmt.Printf("NewAccountFromPrivateKey returned error: %s", err)
        return
    }

    // Create namespace id from it's name
    namespaceId, err := sdk.NewNamespaceIdFromName("super_me")
    if err != nil {
        fmt.Printf("NewNamespaceIdFromName returned error: %s", err)
        return
    }

    // Create mosaic id from it's id
    mosaicId, err := sdk.NewMosaicId(0)
    if err != nil {
        fmt.Printf("NewMosaicId returned error: %s", err)
        return
    }

    // Create a address alias transaction
    transaction, err := client.NewMosaicAliasTransaction(
        // The maximum amount of time to include the transaction in the blockchain.
        sdk.NewDeadline(time.Hour),
        // The mosaic id which we want to link.
        mosaicId,
        // The namespace id which we want to link.
        namespaceId,
        // The type of action ( in this case we want to link entities ).
        sdk.AliasLink,
    )
    if err != nil {
        fmt.Printf("NewMosaicAliasTransaction returned error: %s", err)
        return
    }

    // Sign transaction
    signedTransaction, err := account.Sign(transaction)
    if err != nil {
        fmt.Printf("Sign returned error: %s", err)
        return
    }

    // Announce transaction
    _, err = client.Transaction.Announce(context.Background(), signedTransaction)
    if err != nil {
        fmt.Printf("Transaction.Announce returned error: %s", err)
        return
    }
}
```