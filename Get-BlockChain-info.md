### Get the current height of the chain
- Returns the current height of the blockchain.

```rust
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let blockchain_height = client.chain_api().get_blockchain_height().await;

    match blockchain_height {
        Ok(_res) => println!("{}", _res),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get BlockInfo for a given block height

- Following parameters required:
  - **height** - height of block to get info from

```rust
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let height = 1;

    let block_by_height = client.block_api().get_block_by_height(height).await;

    match block_by_height {
        Ok(resp) => println!("{}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get an array of BlockInfo for a given block height and limit

- Following parameters required:
  - **height** - height of block to get info from
  - **limit** - how many block infos to return

```rust
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let height = 1;
    let limit = 25;

    let blocks_by_height_with_limit = client
        .block_api()
        .get_blocks_by_height_with_limit(height, limit)
        .await;

    match blocks_by_height_with_limit {
        Ok(blocks) => blocks
            .iter()
            .for_each(|block_info| println!("{}", block_info)),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get transactions from a block

- Following parameters required:
  - **height** - height of block to get transactions from

```rust
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let height = 929413;

    let block_transactions = client
        .block_api()
        .get_block_transactions(height, None, None)
        .await;

    match block_transactions {
        Ok(transactions) => transactions
            .iter()
            .for_each(|tx_info| println!("{}", tx_info)),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get the current score of the chain

```rust
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let blockchain_score = client.chain_api().get_blockchain_score().await;

    match blockchain_score {
        Ok(resp) => println!("{}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get the storage information

```rust
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let blockchain_storage = client.chain_api().get_blockchain_storage().await;

    match blockchain_storage {
        Ok(resp) => println!("{}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```

