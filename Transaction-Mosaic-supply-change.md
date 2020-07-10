
### Mosaic supply change transaction

Mosaic supply change transaction is used to assign supply to a mosaic.
This is done via a **NewMosaicSupplyChangeTransaction()**.

- Following parameters are required:
  - **asset_id** - Mosaic identifier.
  - **supply_type**
    - `Increase`
    - `Decrease`
  - **delta** - The amount of supply to increase or decrease.

```rust
use xpx_chain_sdk::account::Account;
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::mosaic::{MosaicId, MosaicSupplyType};
use xpx_chain_sdk::transaction::{Deadline, MosaicSupplyChangeTransaction};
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

    let supply_type = MosaicSupplyType::Increase;

    let asset_id = MosaicId::from_hex("389B57CFE6FB5394").unwrap();

    let delta = Uint64::new(100000);

    let mosaic_supply =
        MosaicSupplyChangeTransaction::new(deadline, supply_type, asset_id, delta, network_type);

    if let Err(err) = &mosaic_supply {
        panic!("{}", err)
    }

    let sig_mosaic_supply = account.sign(mosaic_supply.unwrap(), generation_hash);

    if let Err(err) = &sig_mosaic_supply {
        panic!("{}", err)
    }

    let sig_transaction = &sig_mosaic_supply.unwrap();

    println!("Singer: \t{}", account.public_key_string());
    println!("Hash: \t\t{}", sig_transaction.get_hash());

    let response = client.transaction_api().announce(&sig_transaction).await;

    match response {
        Ok(resp) => println!("{}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```