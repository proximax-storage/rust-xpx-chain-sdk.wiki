### Mosaic definition transaction

Before a mosaic can be created or transferred, a corresponding
definition of the mosaic has to be created and published to the network.
This is done via a **NewMosaicDefinitionTransaction()**.

- Following parameters are required:
  - **nonce** - TODO
  - **owner_public_account** - public key of future mosaic owner
  - **properties**:
      - supply mutable - The creator can choose between a definition
      that allows a mosaic supply change at a later point or a
      immutable supply. In the first case the creator is only allowed
      to decrease the supply within the limits of mosaics owned.
      - transferability - The creator can choose if the mosaic can be
      transferred to and from arbitrary accounts, or only allowing itself
      to be the recipient once transferred for the first time.
      - divisibility - Determines up to what decimal place the mosaic can
      be divided. Divisibility of 3 means that a mosaic can be divided
      into smallest parts of 0.001 mosaics. The divisibility must be in
      the range of 0 and 6.
      - duration - The number of confirmed blocks we would like to rent
      our namespace for. Should be inferior or equal to namespace duration.

```rust
use xpx_chain_sdk::account::Account;
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::mosaic::{MosaicNonce, MosaicProperties};
use xpx_chain_sdk::transaction::{Deadline, MosaicDefinitionTransaction};
use xpx_chain_sdk::Uint64;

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

    let nonce = MosaicNonce::random();

    let owner_public_account = account.public_account_to_owned();

    let properties = MosaicProperties::new(true, true, 6, Uint64::new(0)).unwrap();

    let mosaic_definition = MosaicDefinitionTransaction::new(
        deadline,
        nonce,
        owner_public_account,
        properties,
        network_type,
    );

    if let Err(err) = &mosaic_definition {
        panic!("{}", err)
    }

    let sig_mosaic_definition = account.sign(mosaic_definition.unwrap(), generation_hash);

    if let Err(err) = &sig_mosaic_definition {
        panic!("{}", err)
    }

    let sig_transaction = &sig_mosaic_definition.unwrap();

    println!("Singer: \t{}", account.public_key_string());
    println!("Hash: \t\t{}", sig_transaction.get_hash());

    let response = client.transaction_api().announce(sig_transaction).await;

    match response {
        Ok(resp) => println!("{}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```