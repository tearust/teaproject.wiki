## How to Mine With Your Own Hardware
Starting in epoch 5, contestants will use their own hardware to mine on the TEA network. You can use your home computer (provided you have shell access to run docker and have [a way to get an IP address](https://help.edovia.com/hc/en-us/articles/115010872388-Making-your-computer-reachable-remotely-without-Screens-Connect) that is reachable from the outside world). For most people it will be easiest to use a cloud virtual server provider. In this guide we will use [Digitalocean's](https://digitalocean.com) smallest 1G droplet for our mining machine.

## The More Powerful Camellia (CML) Seeds Are for Mining
Note that Type C CML are not allowed to host TApps. You can setup miners for these to earn public service rewards (like remote attestation) though the ROI will likely not be worth the cost. Type C CML seeds are probably best used for either securing TEA loans or for staking into other mining machines.

You can plant a type A or type B CML seed into a mining machine to host TApps. Type A or B Camellia seed can be purchased using the [marketplace](https://wallet.teaproject.org/#/auction_store).

## Plant Your Newly Purchased Seed into a Mining Machine
You'll need a mining machine to plant your CML seeds into. This guide will use [Digitalocean's](https://digitalocean.com) 1GB droplet with Ubuntu 20.04 as the operating system.






<img width="1388" alt="Screen Shot 2021-10-18 at 10 50 18 AM" src="https://user-images.githubusercontent.com/86096370/137783298-d93cda3d-eb34-4e13-9db9-d596d2a3f040.png">


<img width="1150" alt="St-1" src="https://user-images.githubusercontent.com/86096370/137788027-63f90793-f89d-43a5-808f-22bdb74bc6a7.png">


<img width="1120" alt="St-2" src="https://user-images.githubusercontent.com/86096370/137788039-426a906d-bfe1-4a7f-8f5c-f5a6beff590e.png">


<img width="1161" alt="St-3" src="https://user-images.githubusercontent.com/86096370/137788041-9964cd98-962b-4375-ba57-c1bb913dc784.png">


<img width="687" alt="St-4" src="https://user-images.githubusercontent.com/86096370/137788045-a7376b43-1a6f-45d6-9a1c-0014f1b7d9d7.png">


<img width="1295" alt="St-4 1" src="https://user-images.githubusercontent.com/86096370/137788048-6870ff36-5024-4dce-a374-6c0b6f46534e.png">


<img width="965" alt="St-5" src="https://user-images.githubusercontent.com/86096370/137788050-6ff2081c-3b01-42cf-8c03-8ec5acc78fc0.png">


<img width="778" alt="St-6" src="https://user-images.githubusercontent.com/86096370/137788052-1579c6d8-4b84-4ec7-a99d-30dd3cd4c4aa.png">


<img width="1101" alt="St-7" src="https://user-images.githubusercontent.com/86096370/137788054-7e218b4c-c60e-4705-a5cd-6ae52366f654.png">



## Managing Your TEA Mining Machine
- If you need to temporarily stop your mining machine: `docker-compose down`
- After stopping it, you can bring it back online using this command: `docker-compose up -d`

Note that your miner being offline could potentially cause TApps to go into **pending** status if it was required for reaching the minimum number of miners for that TApp. Also note that staying offline for 1000 blocks will cause you to lose your mining deposit (100T).

*If you've already run the script but need to start over from scratch (e.g. a new epoch is starting), follow the direction below to delete the current installation.*

- Stop the docker container: `docker-compose down`
- Remove all the files in the *delegator-resources/* directory:
```
cd delegator-resources/
rm -rf *
rm -rf .*
cd ..
rmdir delegator-resources/
```
- You can now run the shell script provided in the TEA browser wallet to setup your miner.
