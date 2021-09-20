# Creator is the owner of the TApp

Whoever creates a TApp is the owner. The owner can decide the host billing model and pricing. Of course, an initial funding amount (in TEA tokens) is required to start a TApp. The owner will take the 30% bonding curve incentive - every buy action on the token's bonding curve will 

# Creating New TApp

The owner will choose the following parameters when creating new TApps:

- Max CML hosts. This number has to be greater than the min requirement (3). But if it's too big, less dividend is shared to all investors, including the owner themselves. Suggested amount is 5 or 6.
- Min CML hosts. This is fixed at 3. If there is ever less than 3 hosts, the TApp cannot start.
- Host performance requirement. The minimum remaining performance number a CML must have to host this TApp. The default number is 3000.
- Every hosting CML will receive a number of tokens. This number is the number of TApp tokens issued to the hosting CML. The higher this number, the more attractive it is to the miners. If this number is too low, miners would like to host other TApps instead.

# More on the Minimum Hosting Performance Requirement
The **Host performance requirement** is also a measure of how much performance is taken away from the CML's remaining performance. Consider the following scenario:

- The **TApp A** has a hosting performance requirement of 5000.
- The **TApp B** has a hosting performance requirement of 3500.
- The miner's CML is a **C** seed currently mining at a peak performance level of 10000. It's currently not hosting any TApps.

When this CML hosts **TApp A**, it will now have 10000 - 5000 = 5000 performance remaining. And when it hosts **TApp B**, it will now have 5000 - 3500 = 1500 performance remaining. That means it wouldn't be able to host a TApp with a minimum performance requirement of 2000 or higher but could host another TApp requiring 1500 or lower performance level.

Note that that the performance level of a CML seed changes over its lifetime. As it grows old towards a less productive state, its performance level may drop below what's required by the TApps it's hosting. In our example above, when the CML performance dips below 8500, **TApp B** will remove the CML from its hosting roster. The performance level that was being used by the TApp is returned to the CML when it has been removed.

# TApps Topic List

Everyone can create TApps, but the topics (the Youtube or Twitter links) have to be in the sudo list.
Every link can be used by only one TApp. If all links are used by other TApps, you'll have to wait until any of them die or new links are added to the list.

- All topic in the list have to be preapproved by sudo. They must relate to and promote the TEA project on their social media network.

- Anyone can propose new links in our Telegram channel. If it gets approved, the proposer has priority in creating this TApp.

# Staking TApp Tokens

In this new model, the hosting miners share both the profit and the risk with the TApp owners. There is no fixed income from hosting service. The host need to use the CML's performance to host a TApp. In return, they'll get staking TApp tokens. Host miners can receive profit sharing (consuming profit). But as long as the CML is still hosting, the staking tokens cannot be sold.
