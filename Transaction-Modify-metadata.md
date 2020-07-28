### Modify metadata transactions

Metadata is a feature of ProximaX Sirius, which allows to attach some
data in format of maps `HashMap<String, String>`. Metadata can be attached
to `Address`, `Mosaic`, and `Namespace`.


#### Attach metadata to Address

This is done via a **MetadataAddressTransaction::new()**.

- Following parameters are required:
  - **Address** - address to attach metadata
  - **modifications** - an vector of MetadataModification which consists of:
    - MetadataModificationType - type of modification. Supported types:
      - `Add`
      - `Remove`
    - Metadata key
    - Metadata value

```rust
use xpx_chain_sdk::account::Account;
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::metadata::{MetadataModification, MetadataModificationType};
use xpx_chain_sdk::transaction::{Deadline, MetadataAddressTransaction};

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

    let private_key: &str = "7D3E959EB0CD69CC1DB6E9C62CB81EC52747AB56FA740CF18AACB5003429AD2E";

    let account = Account::from_private_key(private_key, network_type).unwrap();

    let metadata_address_transaction = MetadataAddressTransaction::new(
        deadline,
        account.address(),
        vec![
            MetadataModification::new(MetadataModificationType::Add, "sdk_1", "rust_v1"),
            MetadataModification::new(MetadataModificationType::Add, "sdk_2", "rust_v2"),
        ],
        network_type,
    );

    if let Err(err) = &metadata_address_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(metadata_address_transaction.unwrap(), generation_hash);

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

#### Attach metadata to Mosaic

This is done via a **NewModifyMetadataMosaicTransaction()**.

- Following parameters are required:
  - **mosaic_id** - mosaic identifier to attach metadata
  - **modifications** - an vector of Metadata Modification which consists of:
    - MetadataModificationType - type of modification. Supported types:
      - `Add`
      - `Remove`
    - Metadata key
    - Metadata value

```rust
use xpx_chain_sdk::account::Account;
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::metadata::{MetadataModification, MetadataModificationType};
use xpx_chain_sdk::mosaic::MosaicId;
use xpx_chain_sdk::transaction::{Deadline, MetadataMosaicTransaction};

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

    let private_key: &str = "7D3E959EB0CD69CC1DB6E9C62CB81EC52747AB56FA740CF18AACB5003429AD2E";

    let account = Account::from_private_key(private_key, network_type).unwrap();

    let mosaic_id = MosaicId::from_hex("497AF7D1A5820108").unwrap();

    let modifications = vec![
        MetadataModification::new(MetadataModificationType::Add, "sdk_1", "rust_v1"),
        MetadataModification::new(MetadataModificationType::Add, "sdk_2", "rust_v2"),
    ];

    let metadata_mosaic_transaction =
        MetadataMosaicTransaction::new(deadline, mosaic_id, modifications, network_type);

    if let Err(err) = &metadata_mosaic_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(metadata_mosaic_transaction.unwrap(), generation_hash);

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

#### Attach metadata to Namespace

This is done via a **MetadataNamespaceTransaction::new()**.

- Following parameters are required:
  - **namespace_id** - namespace identifier for metadata to add
  - **modifications** - an vector of Metadata Modification which consists of:
    - MetadataModificationType - type of modification. Supported types:
      - `Add`
      - `Remove`
    - Metadata key
    - Metadata value

```rust
use xpx_chain_sdk::account::Account;
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::metadata::{MetadataModification, MetadataModificationType};
use xpx_chain_sdk::namespace::NamespaceId;
use xpx_chain_sdk::transaction::{Deadline, MetadataNamespaceTransaction};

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

    let private_key: &str = "7D3E959EB0CD69CC1DB6E9C62CB81EC52747AB56FA740CF18AACB5003429AD2E";

    let account = Account::from_private_key(private_key, network_type).unwrap();

    let namespace_id = NamespaceId::from_name("rust.latam").unwrap();

    let modifications = vec![
        MetadataModification::new(MetadataModificationType::Add, "sdk_1", "rust_v1"),
        MetadataModification::new(MetadataModificationType::Add, "sdk_2", "rust_v2"),
    ];

    let metadata_namespace_transaction =
        MetadataNamespaceTransaction::new(deadline, namespace_id, modifications, network_type);

    if let Err(err) = &metadata_namespace_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(metadata_namespace_transaction.unwrap(), generation_hash);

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