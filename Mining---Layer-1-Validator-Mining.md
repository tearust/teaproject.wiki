# Hardware Prerequisites for Layer-1 Mining
Becoming a layer-1 validator is hardware-intensive and requires the following:

- **CPU** - Intel Core i7-7700K CPU @ 4.20GHz
- **Storage** - A NVMe solid state drive. Should be reasonably sized to deal with blockchain growth. Starting around 80GB - 160GB will be okay for the first six months of Polkadot, but will need to be re-evaluated every six months.
- **Memory** - 64GB. 

# Setting Up Validator Staking Rewards

1. Create the config and data directories:
```
sudo mkdir -p /opt/data/
sudo mkdir -p /opt/compose/ 
```

2. Download the docker file:
`curl -L https://github.com/tearust/delegator-resources/blob/master/docker-compose.yaml`

3. Add `--validator` as an argument line to `tea-camellia`:
```
vi docker-compose.yaml
:g/canary/--validator
:wq
```

4. Bring Up the Validator Node

`docker-compose up -d`

5. Generate new keys using `subkey`
- Use the `--fast` flag to get the dependencies without needing to install the Substrate and Subkey binary:

`curl https://getsubstrate.io -sSf | bash -s -- --fast`

- Install only `subkey`, at a specific version:

`cargo install --force subkey --git https://github.com/paritytech/substrate --version 2.0.1 --locked`

- Generate your key:

`subkey generate`

6. Add key to the keystore

Follow the [guide here](https://docs.substrate.io/tutorials/v3/private-network/#add-keys-to-the-keystore) to insert the `grandpa` private key.

You can connect to the [Polkadot staking page here](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Fwallet.teaproject.org%2Fwss1#/staking).
