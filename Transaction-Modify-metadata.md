### Modify metadata transactions

Metadata is a feature of ProximaX Catapult, which allows to attach some
data in format of maps `map[string]string`. Metadata can be attached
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