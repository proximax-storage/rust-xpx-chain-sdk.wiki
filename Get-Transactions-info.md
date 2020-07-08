### Get transaction information by transaction id or hash

- Following parameters required:
  - **transaction_id** - identifier of transaction to get info about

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

    //let transaction_id: &str = "5EFDF00E65A9F700013D4886";
    let transaction_id: &str = "6D8F2FD27956B5E7536379F70694F9CA1D1069125DD120D52677755EC295F8CF";

    let transaction = client.transaction_api().get_transaction(transaction_id).await;

    match transaction {
        Ok(tx) => println!("{}", tx),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get transaction informations for a given vector of transaction ids or hashes

- Following parameters required:
  - **transaction_ids** - vector of identifiers of transaction to get info about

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

    //let transaction_ids: Vec<&str> = vec!["5EFD3D1A65A9F700013D2FDE", "5EFD3E1665A9F700013D3000"];
    let transaction_ids: Vec<&str> = vec![
        "1E58FE6DE47A69D32A278BC22D78FE9C8DE230066445417628A9997DA1A7CB3A",
        "3030EA9495B32DA2ED75FA9E65F009C16347EFD0874B6768C707100A4D8A180B",
    ];

    let transactions = client
        .transaction_api()
        .get_transactions(transaction_ids)
        .await;

    match transactions {
        Ok(tx) => println!("{:?}", tx),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get transaction status for transaction hash or id

- Following parameters required:
  - **hash** - The transaction hash.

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

    let hash: &str = "1E58FE6DE47A69D32A278BC22D78FE9C8DE230066445417628A9997DA1A7CB3A";

    let transaction_status = client.transaction_api().get_transaction_status(hash).await;

    match transaction_status {
        Ok(status) => println!("{}", status),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get transaction statuses for a given vector of transaction hashes or ids

- Following parameters required:
  - **** - identifier of transaction to get their statuses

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

    let hashes: Vec<&str> = vec![
        "1E58FE6DE47A69D32A278BC22D78FE9C8DE230066445417628A9997DA1A7CB3A",
        "3030EA9495B32DA2ED75FA9E65F009C16347EFD0874B6768C707100A4D8A180B",
    ];

    let transaction_status = client
        .transaction_api()
        .get_transactions_statuses(hashes)
        .await;

    match transaction_status {
        Ok(status) => println!("{:?}", status),
        Err(err) => eprintln!("{}", err),
    }
}
```