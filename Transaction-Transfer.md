### Transfer Transaction

Transfer transaction is used to send assets between two accounts. It can hold a message of length 1024.

- Following parameters required:
  - **recipient** - The address of the recipient account.
  - **mosaics** - The vector of mosaics to be sent.
  - **message** - The transaction message of 1024 characters.

```rust
use xpx_chain_sdk::account::{Account, Address};
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::message::PlainMessage;
use xpx_chain_sdk::mosaic::Mosaic;
use xpx_chain_sdk::transaction::{Deadline, TransferTransaction};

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

    let private_key: &str = "86258172F90639811F2ABD055747D1E11B55A64B68AED2CEA9A34FBD6C0BE790";

    let account = Account::from_private_key(private_key, network_type).unwrap();

    // Deadline default 1 hour
    // let deadline = Deadline::new(1, 0, 0);
    let deadline = Deadline::default();

    let recipient = Address::from_raw("VC4A3Z6ALFGJPYAGDK2CNE2JAXOMQKILYBVNLQFS").unwrap();

    let message = PlainMessage::new("Transfer From ProximaX Rust SDK");
    
    let mosaics = vec![Mosaic::xpx(1)];

    let transfer_transaction = TransferTransaction::new(
        deadline,
        recipient,
        mosaics,
        message,
        network_type,
    );

    if let Err(err) = &transfer_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(transfer_transaction.unwrap(), generation_hash);

    let sig_tx = match &sig_transaction {
        Ok(sig) => sig,
        Err(err) => panic!("{}", err),
    };

    println!("Singer: \t{}", account.public_key_string());
    println!("Hash: \t\t{}", sig_tx.get_hash());

    let response = client.transaction_api().announce(&sig_tx).await;

    match response {
        Ok(resp) => println!("{} \n", resp),
        Err(err) => eprintln!("{}", err),
    };
}
```

### Transfer Transaction with a Namespace

Transfer transaction is used to send assets between two accounts. It can hold a message of length 1024.

- Following parameters required:
  - **recipient** - The namespace id of the recipient account.
  - **mosaics** - The vector of mosaics to be sent.
  - **message** - The transaction message of 1024 characters.

```rust
use xpx_chain_sdk::account::Account;
use xpx_chain_sdk::api::SiriusClient;
use xpx_chain_sdk::message::PlainMessage;
use xpx_chain_sdk::mosaic::Mosaic;
use xpx_chain_sdk::namespace::NamespaceId;
use xpx_chain_sdk::transaction::{Deadline, TransferTransaction};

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

    let private_key: &str = "86258172F90639811F2ABD055747D1E11B55A64B68AED2CEA9A34FBD6C0BE790";

    let account = Account::from_private_key(private_key, network_type).unwrap();

    // Deadline default 1 hour
    // let deadline = Deadline::new(1, 0, 0);
    let deadline = Deadline::default();

    let recipient = NamespaceId::from_name("mynamespace").unwrap();

    let message = PlainMessage::new("Transfer From ProximaX Rust SDK");

    let mosaics = vec![Mosaic::xpx(1)];

    let transfer_transaction =
        TransferTransaction::with_namespace(deadline, recipient, mosaics, message, network_type);

    if let Err(err) = &transfer_transaction {
        panic!("{}", err)
    }

    let sig_transaction = account.sign(transfer_transaction.unwrap(), generation_hash);

    let sig_tx = match &sig_transaction {
        Ok(sig) => sig,
        Err(err) => panic!("{}", err),
    };

    println!("Singer: \t{}", account.public_key_string());
    println!("Hash: \t\t{}", sig_tx.get_hash());

    let response = client.transaction_api().announce(&sig_tx).await;

    match response {
        Ok(resp) => println!("{} \n", resp),
        Err(err) => eprintln!("{}", err),
    };
}
```