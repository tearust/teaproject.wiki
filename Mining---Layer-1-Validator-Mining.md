# Hardware Prerequisites for Layer-1 Mining
Becoming a layer-1 validator is hardware-intensive and requires the following:

- **CPU** - Intel Core i7-7700K CPU @ 4.20GHz
- **Storage** - A NVMe solid state drive. Should be reasonably sized to deal with blockchain growth. Starting around 80GB - 160GB will be okay for the first six months of Polkadot, but will need to be re-evaluated every six months.
- **Memory** - 64GB. 

# Set Up Your Machine for Validator Staking Rewards
- This setup guide should only be used after you've already setup your machine for [CML mining](https://github.com/tearust/teaproject/wiki/Mining-With-Your-Own-Hardware) by running the miner installation script.

# 1. Edit your layer-1 configuration file (Optional) 
You can ignore this step if you use the validator script to init or update your node.

First `cd` into the `delegator-resources` subdirectory containing your mining machine installation scripts and edit the `docker-compose.yaml` file by adding `--validator` as an argument line to `tea-camellia`:

<img width="574" alt="Screen Shot 2021-11-24 at 2 13 57 PM" src="https://user-images.githubusercontent.com/86096370/143319480-715cbd80-aa44-4e33-b968-20174744c0d6.png">

# 2. Use "author_rotateKeys" RPC to get your session key
In your sever terminal type the following command:
```
curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_rotateKeys", "params":[]}' http://localhost:9933
```

If call RPC successfully, you should see returns like the following:
```
{"jsonrpc":"2.0","result":"<your session key>","id":1}
```

The "result" value is your session key of the layer1 node.

# 3. Connect to the validator staking page
You can connect to the [Polkadot staking page here](https://polkadot.js.org/apps/?rpc=ws%3A%2F%2F127.0.0.1%3A9944#/staking) and apply to be a validator using the session key generated in step2.
