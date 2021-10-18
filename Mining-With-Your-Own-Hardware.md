## How to Mine With Your Own Hardware
Starting in epoch 5, contestants will use their own hardware to mine on the TEA network. You can use your home computer (provided you have shell access to run docker and have [a way to get an IP address](https://help.edovia.com/hc/en-us/articles/115010872388-Making-your-computer-reachable-remotely-without-Screens-Connect) that is reachable from the outside world). For most people it will be easiest to use a cloud virtual server provider. In this guide we will use [Digitalocean's](https://digitalocean.com) smallest 1G droplet for our mining machine.

## The More Powerful Camellia (CML) Seeds Are for Mining
Note that Type C CML are not allowed to host TApps. You can setup miners for these to earn public service rewards (like remote attestation) though the ROI will likely not be worth the cost. Type C CML seeds are probably best used for either securing TEA loans or for staking into other mining machines.

You can plant a type A or type B CML seed into a mining machine to host TApps. Type A or B Camellia seed can be purchased using the [marketplace](https://wallet.teaproject.org/#/auction_store).

## Plant Your Newly Purchased Seed into a Mining Machine
You'll need a mining machine to plant your CML seeds into. This guide will use [Digitalocean's](https://digitalocean.com) 1GB droplet with Ubuntu 20.04 as the operating system.






## Managing Your TEA Mining Machine
- If you need to temporarily stop your mining machine: `docker-compose down`
- After stopping it, you can bring it back online using this command: `docker-compose up -d`

Note that your miner being offline could potentially cause TApps to go into **pending** status if it was required for reaching the minimum number of miners for that TApp. Also note that staying offline for 1000 blocks will cause you to lose your mining deposit (100T).

*If you've already run the script but need to start over from scratch (e.g. a new epoch is starting), here's how to delete it*

- Stop the docker container: `docker-compose down`
- Remove all the files in the *delegator-resources/* directory:
```
cd delegator-resources/
rm -rf *
rm -rf .*
cd ..
rmdir delegator-resources/
```

