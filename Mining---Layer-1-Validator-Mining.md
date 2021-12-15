# Hardware Prerequisites for Layer-1 Mining
Becoming a layer-1 validator is hardware-intensive and requires the following:

- **CPU** - Intel Core i7-7700K CPU @ 4.20GHz
- **Storage** - A NVMe solid state drive. Should be reasonably sized to deal with blockchain growth. Starting around 80GB - 160GB will be okay for the first six months of Polkadot, but will need to be re-evaluated every six months.
- **Memory** - 64GB. 

# Set Up Your Machine for Validator Staking Rewards
- This setup guide should only be used after you've already setup your machine for [CML mining](https://github.com/tearust/teaproject/wiki/Mining-With-Your-Own-Hardware) by running the miner installation script.

# 1. Edit your layer-1 configuration file 
First `cd` into the `delegator-resources` subdirectory containing your mining machine installation scripts and edit the `docker-compose.yaml` file by adding `--validator` as an argument line to `tea-camellia`:

<img width="574" alt="Screen Shot 2021-11-24 at 2 13 57 PM" src="https://user-images.githubusercontent.com/86096370/143319480-715cbd80-aa44-4e33-b968-20174744c0d6.png">

# 2. Restart docker so changes take affect 

From the `delegator-resources` directory, execute the following command:

`./tools.sh restart`

# 3. Use SSH to make a tunnel

To access layer-1 of our remote server through https://polkadot.js.org/apps , a simple way is use ssh tunnel like this:
```
ssh -L 9944:127.0.0.1:9944 -L 9933:127.0.0.1:9933 -N -T root@222.222.222.222
```
Note the username and IP in `root@222.222.222.222` should be replaced with your server's username and IP address.

After the ssh tunnel is established successfully, we can access layer-1 of our server through https://polkadot.js.org/apps/?rpc=ws%3A%2F%2F127.0.0.1%3A9944#/explorer

# 4. Insert BABE key
You can use the `subkey generate` command located in the `delegator-resources` directory to generate your required keys for validator mining. You'll then add these keys to the keystore of the user running layer-1.

**1.** Generate your sr25519 **BABE** key by running the following command:

`subkey generate --scheme sr25519` 

Output will be like the following which we'll use as an example to assign the keystore in the Polkadot{.js} wallet:

<img width="1328" alt="babe-key" src="https://user-images.githubusercontent.com/86096370/143934556-41d80324-36c7-47bf-a1f7-1cbad948891c.png">

**2.** Navigate to the [rpc page](https://polkadot.js.org/apps/?rpc=ws%3A%2F%2F127.0.0.1%3A9944#/rpc) and insert the BABE key as follows:

<img width="1644" alt="图片" src="https://user-images.githubusercontent.com/3713930/142983745-07993adb-a83e-47e6-b976-fcaca31dfb1f.png">

Be careful about any extra white space, otherwise the inserted key might not be what you expect.

# 5. Insert Grandpa key

**1.** Generate your ed25519 **Grandpa** key by running the following command:

`subkey generate --scheme ed25519` 

Output will be like the following which we'll use as an example to assign the keystore in the Polkadot{.js} wallet:

<img width="1325" alt="grandpa-key" src="https://user-images.githubusercontent.com/86096370/143934558-3303bbb2-da1b-48b6-a862-acef58e1fd64.png">

**2.** Navigate to the [rpc page](https://polkadot.js.org/apps/?rpc=ws%3A%2F%2F127.0.0.1%3A9944#/rpc) and insert the Grandpa key:

<img width="1658" alt="图片" src="https://user-images.githubusercontent.com/3713930/142984330-986d103e-2a5a-4d61-96d7-7c90278f4a18.png">

Again be careful that there's no extra white space.

**After inserting the grandpa key you should restart to let the changes take effect, the restart steps are: **

From the `delegator-resources` directory, execute the following command:

`./tools.sh restart`

# 6. Connect to the validator staking page
You can connect to the [Polkadot staking page here](https://polkadot.js.org/apps/?rpc=ws%3A%2F%2F127.0.0.1%3A9944#/staking) and apply to be a validator using the BABE key generated earlier.
