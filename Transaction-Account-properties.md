### Account properties transactions

#### Address

An account can decide to receive transactions only from
an allowed list of addresses. Similarly, an account can
specify a list of addresses that don't want to receive transactions from.
This is done via a **AccountPropertiesAddressTransaction::new()**.

- Following parameters required:
  - **AccountPropertyType** - Type of address property to be updated. Supported types:
    - `BlockAddress`
    - `AllowAddress`
  - **AccountPropertiesAddressModification** - The vector of address
  modifications to be added or removed. Modifications consists from:
    - Types of modification update:
      - `ADD_PROPERTY`
      - `REMOVE_PROPERTY`
    - **Address** - address to Block or Allow transactions from


```rust
use xpx_chain_sdk::account::{
    Account, AccountPropertiesAddressModification, AccountPropertyType, Address, ADD_PROPERTY,
};
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::transaction::{AccountPropertiesAddressTransaction, Deadline};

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

    println!("{}", account);
    let properties_address_transaction = AccountPropertiesAddressTransaction::new(
        deadline,
        AccountPropertyType::BlockAddress,
        vec![AccountPropertiesAddressModification::new(
            ADD_PROPERTY,
            Address::from_raw("VCAEM4A2O3FDANHJICR5UVQUHIB3AOQEUO7L6QQN").unwrap(),
        )],
        network_type,
    );

    if let Err(err) = &properties_address_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(properties_address_transaction.unwrap(), generation_hash);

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

#### Mosaic

An account can configure a filter to permit incoming transactions only if all
the mosaics attached are allowed. On the other hand, the account can refuse
to accept transactions containing a mosaic listed as blocked.
This is done via a **AccountPropertiesMosaicTransaction::new()**.

- Following parameters required:
  - **AccountPropertyType** - Type of address property to be updated. Supported types:
    - `BlockMosaic`
    - `AllowMosaic`
  - **AccountPropertiesMosaicModification** - The vector of mosaic
  modifications to be added or removed. Modifications consists from:
    - Types of modification update:
      - `ADD_PROPERTY`
      - `REMOVE_PROPERTY`
    - **MosaicID** - mosaic identifier

```rust
use xpx_chain_sdk::account::{
    Account, AccountPropertiesMosaicModification, AccountPropertyType, ADD_PROPERTY,
};
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::mosaic::MosaicId;
use xpx_chain_sdk::transaction::{AccountPropertiesMosaicTransaction, Deadline};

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

    let properties_mosaic_transaction = AccountPropertiesMosaicTransaction::new(
        deadline,
        AccountPropertyType::BlockMosaic,
        vec![AccountPropertiesMosaicModification::new(
            ADD_PROPERTY,
            MosaicId::from_hex("57701A9B6E746988").unwrap(),
        )],
        network_type,
    );

    if let Err(err) = &properties_mosaic_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(properties_mosaic_transaction.unwrap(), generation_hash);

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

#### Entity

An account can allow/block announcing outgoing transactions with a
determined type. By doing so, it increases its security, preventing
the announcement by mistake of undesired transactions.
This is done via a **AccountPropertiesEntityTypeTransaction::new()**.

- Following parameters required:
  - **AccountPropertyType** - Type of entity property to be updated. Supported types:
    - `BlockTransaction`
    - `AllowTransaction`
  - **AccountPropertiesEntityTypeModification** - The vector of entity
  modifications to be added\removed. Modifications consists from:
    - Types of modification update:
      - `ADD_PROPERTY`
      - `REMOVE_PROPERTY`
    - **TransactionType** - type of transaction. Supported types:
      - `AccountRestrictionAddress`
      - `AccountRestrictionMosaic`
      - `AccountRestrictionEntity`
      - `AddressAlias`
      - `AggregateBonded`
      - `AggregateCompleted`
      - `LinkAccount`
      - `Lock`
      - `ModifyMetadataAddress`
      - `ModifyMetadataMosaic`
      - `ModifyMetadataNamespace`
      - `ModifyContract`
      - `ModifyMultisigAccount`
      - `MosaicAlias`
      - `MosaicDefinition`
      - `MosaicSupplyChange`
      - `RegisterNamespace`
      - `SecretLock`
      - `SecretProof`

```rust
use xpx_chain_sdk::account::{
    Account, AccountPropertiesEntityTypeModification, AccountPropertyType, ADD_PROPERTY,
};
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::transaction::{
    AccountPropertiesEntityTypeTransaction, Deadline, TransactionType,
};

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

    let properties_entity_transaction = AccountPropertiesEntityTypeTransaction::new(
        deadline,
        AccountPropertyType::BlockTransaction,
        vec![AccountPropertiesEntityTypeModification::new(
            ADD_PROPERTY,
            TransactionType::AccountLink,
        )],
        network_type,
    );

    if let Err(err) = &properties_entity_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(properties_entity_transaction.unwrap(), generation_hash);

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
