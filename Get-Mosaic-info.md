### Get mosaic information

- Following parameters required:
  - **mosaic_id** - mosaic identifier to get info about

```rust
use xpx_chain_sdk::mosaic::MosaicId;
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let mosaic_id = MosaicId::from_hex("3C520B7CEB2F7099").unwrap();

    let mosaic_info = client.mosaic_api().get_mosaic_info(mosaic_id).await;

    match mosaic_info {
        Ok(resp) => println!("{}", resp),
        Err(err) => panic!("{}", err),
    }
}
```

### Get information for vector of mosaics

- Following parameters required:
  - **mosaic_ids** - vector of mosaics identifiers to get info about

```rust
use xpx_chain_sdk::mosaic::MosaicId;
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let mosaic_ids: Vec<MosaicId> = vec![
        MosaicId::from_hex("3C520B7CEB2F7099").unwrap(),
        MosaicId::from_hex("6208AE4D56451357").unwrap(),
    ];

    let mosaics_info = client.mosaic_api().get_mosaics_info(mosaic_ids).await;

    match mosaics_info {
        Ok(resp) => println!("{:?}", resp),
        Err(err) => panic!("{}", err),
    }
}
```

### Get readable names for a set of mosaics

- Following parameters required:
  - **mosaic_ids** - the vector of mosaic identifiers.

```rust
use xpx_chain_sdk::mosaic::MosaicId;
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let mosaic_ids: Vec<MosaicId> = vec![
        MosaicId::from_hex("3C520B7CEB2F7099").unwrap(),
        MosaicId::from_hex("6208AE4D56451357").unwrap(),
    ];

    let mosaics_names = client.mosaic_api().get_mosaics_names(mosaic_ids).await;

    match mosaics_names {
        Ok(mosaic_names) => println!("{:?}", mosaic_names),
        Err(err) => panic!("{}", err),
    }
}
```
