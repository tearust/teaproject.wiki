# Hardware Prerequisites for Layer-1 Mining
Becoming a layer-1 validator is hardware-intensive and requires the following:

- **CPU** - Intel Core i7-7700K CPU @ 4.20GHz
- **Storage** - A NVMe solid state drive. Should be reasonably sized to deal with blockchain growth. Starting around 80GB - 160GB will be okay for the first six months of Polkadot, but will need to be re-evaluated every six months.
- **Memory** - 64GB. 

# Set Up Your Machine for Validator Staking Rewards
- This setup guide should only be used after you've already setup your machine for [CML mining](https://github.com/tearust/teaproject/wiki/Mining-With-Your-Own-Hardware) by running the miner installation script.

- `cd` into the `delegator-resources` subdirectory containing your mining machine installation scripts and edit the `docker-compose.yaml` file by adding `--validator` as an argument line to `tea-camellia`:

<img width="574" alt="Screen Shot 2021-11-24 at 2 13 57 PM" src="https://user-images.githubusercontent.com/86096370/143319480-715cbd80-aa44-4e33-b968-20174744c0d6.png">

1. Bring Up the Validator Node

`docker-compose up -d`

2. Generate new keys using `subkey`
- Use the `--fast` flag to get the dependencies without needing to install the Substrate and Subkey binary:

`curl https://getsubstrate.io -sSf | bash -s`

- Now install only `subkey`, at a specific version:

```
apt-get install cargo
cargo install --force subkey --git https://github.com/paritytech/substrate --version 2.0.1 --locked
```

- Generate your key:

`subkey generate`

3. Add key to the keystore

Follow the [guide here](https://docs.substrate.io/tutorials/v3/private-network/#add-keys-to-the-keystore) to insert the `grandpa` private key.

You can connect to the [Polkadot staking page here](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Fwallet.teaproject.org%2Fwss1#/staking).
