### Get namespace information

- Following parameters required:
  - **namespace_id** - namespace identifier to get info about

```rust
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::namespace::NamespaceId;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let namespace_id = NamespaceId::from_name("rustnamespace").unwrap();

    let namespace_info = client
        .namespace_api()
        .get_namespace_info(namespace_id)
        .await;

    match namespace_info {
        Ok(resp) => println!("{}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get namespaces an account owns

- Following parameters required:
  - **address** - address of account to get namespaces from
  - **pageSize** - pagination
  - **nsId** - TODO

```rust
use xpx_chain_sdk::account::Address;
use xpx_chain_sdk::api::SiriusClient;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    // let network_type = xpx_chain_sdk::network::PUBLIC_TEST;
    let network_type = client.network_type();

    let public_key: &str = "C952A761C0D51940AE77EC44DE93662133B5A2E93F5DCADAB7F972FA91F5DFCD";

    let address = Address::from_public_key(public_key, network_type).unwrap();

    let from_account = client
        .namespace_api()
        .get_namespaces_from_account(address, None, None)
        .await;

    match from_account {
        Ok(resp) => println!("{:?}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```

### Get readable names for a set of namespaces

- Following parameters required:
  - **namespace_ids** - namespace identifiers to get info about

```rust
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::namespace::NamespaceId;

#[tokio::main]
async fn main() {
    let node_url = vec!["http://bctestnet1.brimstone.xpxsirius.io:3000"];

    let sirius_client = SiriusClient::new(node_url).await;
    let client = match sirius_client {
        Ok(resp) => resp,
        Err(err) => panic!("{}", err),
    };

    let namespace_ids: Vec<NamespaceId> = vec![NamespaceId::from("BFFB42A19116BDF6")];

    let namespaces_names = client
        .namespace_api()
        .get_namespaces_names(namespace_ids)
        .await;

    match namespaces_names {
        Ok(resp) => println!("{:?}", resp),
        Err(err) => eprintln!("{}", err),
    }
}
```

