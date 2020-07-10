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
  - **mosaic_id** - The mosaic id which we want to link.
  - **namespace_id** - The namespace id which we want to link.
  - **action_type** - The type of operation `AliasLink`/`AliasUnlink`

```rust
use xpx_chain_sdk::account::Account;
use xpx_chain_sdk::alias::AliasActionType;
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::mosaic::MosaicId;
use xpx_chain_sdk::namespace::NamespaceId;
use xpx_chain_sdk::transaction::{Deadline, MosaicAliasTransaction};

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

    let private_key: &str = "EE5D1277A862A449173C55454740BEE1A29AB837A97507021340B6EA68909097";

    let account = Account::from_private_key(private_key, network_type).unwrap();

    let mosaic_id = MosaicId::from_hex("7622B206326972CF").unwrap();

    let namespace_id = NamespaceId::from_name("rust_namespace").unwrap();

    let action_type = AliasActionType::AliasLink;

    let alias_transaction =
        MosaicAliasTransaction::new(deadline, mosaic_id, namespace_id, action_type, network_type);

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