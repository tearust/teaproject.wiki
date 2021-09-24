# Creator is the owner of the TApp

Whoever creates a TApp is the owner. The owner can decide the host billing model and pricing. Of course, an initial funding amount (in TEA tokens) is required to start a TApp. The owner will take the 30% bonding curve incentive - every buy action on the token's bonding curve will 

# Creating a New TApp
The owner will choose the following parameters when creating new TApps:

# Create New TApp - Name
This is where you give your TApp a name. You'll also choose a symbol for it in the space right below to uniquely identify it in the TApp list.

# Create new TApp - Initial tokens
TApp creators are responsible for their TApp's initial token funding. The number of initial tokens you wish to fund for your TApp. You can click the **Calculate** button to see what your initial cost in TEA will be for funding your chosen number of tokens. 

Note that you as the TApp creator receive the **theta** percentage of whatever funds enter into the bonding curve. When you add TEA for the initial funding, you'll receive **theta** % back in your wallet (e.g. if **theta** is 30% and the initial funding is quoted as 1000T, you'll receive 300T back in your wallet for a net cost of 700T). You will still need to have the entire quoted amount available in your wallet, and you'll receive the **theta** % back as part of the transaction.

# Create new TApp - YouTube Id
The YouTube Id of your YouTube TApp. If the URL of your video is located at https://www.youtube.com/watch?v=qnZAsosHOTo , then the YouTube Id is **qnZAsosHOTo** .

# Create new TApp - Min hosts
The minimum number of hosts that must be hosting this TApp. If there are not enough mining machines to reach the **Min hosts** requirement, then the TApp won't run. The default value = 3.

# Create new TApp - Max allowed hosts 
The maximum number of CML miners who can host this TApp. Note that this number has to be greater than the **Min hosts** requirement. Note that if this number is too large, then the less dividend there is to be shared among all investors, which includes the owner. Suggested number is 5 or 6.

- Host performance requirement. The minimum remaining performance number a CML must have to host this TApp. The default number is 3000.
- Every hosting CML will receive a number of tokens. This number is the number of TApp tokens issued to the hosting CML. The higher this number, the more attractive it is to the miners. If this number is too low, miners would like to host other TApps instead.

# Minimum Hosting Performance Requirement
The **Host performance requirement** is also a measure of how much performance is taken away from the CML's remaining performance. Consider the following scenario:

- The **TApp A** has a hosting performance requirement of 5000.
- The **TApp B** has a hosting performance requirement of 3500.
- The miner's CML is a **C** seed currently mining at a peak performance level of 10000. It's currently not hosting any TApps.

When this CML hosts **TApp A**, it will now have 10000 - 5000 = 5000 performance remaining. And when it hosts **TApp B**, it will now have 5000 - 3500 = 1500 performance remaining. That means it wouldn't be able to host a TApp with a minimum performance requirement of 2000 or higher but could host another TApp requiring 1500 or lower performance level.

Note that that the performance level of a CML seed changes over its lifetime. As it grows old towards a less productive state, its performance level may drop below what's required by the TApps it's hosting. In our example above, when the CML performance dips below 8500, **TApp B** will remove the CML from its hosting roster. The performance level that was being used by the TApp is returned to the CML when it has been removed.

# Create new TApp - Billing model
The TApp creator can choose between two billing models:

1. Fixed TEA payment per 100 blocks - the miners are paid a fixed amount per 100 blocks no matter if there are consume actions or not during the period. This guarantees the miners a set reward regardless of the success of the TApp. 

Example: a landlord collects rent on a restaurant even during Covid-19 when there are no customers.

2. Fixed TApp token and dividend payments per 100 blocks (recommended) - Miners are not entitled to a fixed mining fee in this model. Instead, the hosting miners will receive a number of **staked** tokens in exchange for their hosting services. These staked tokens benefit from the dividends resulting from the TApp getting tipped out. The tips will increase the total supply of the token. This new increased token supply is distributed to all token holders including the miners who own the staked token.

Example: a food court offers its extra space to a restaurant and only collects a percentage of receipts instead of rent. The food court benefits when the restaurant is busy with customers, but doesn't receive anything when the restaurant doesn't have customers.

Note that if option 1 (fixed TEA payment) is chosen, the TApp automatically sells TApp tokens to release the underlying TEA to pay the miners' fixed hosting fee. This causes the token holders' wallet amount to shrink over time. If the TApp does not win the tipping competition, then the investors' TApp tokens will continue to shrink. This could eventually lead to bankruptcy where the investors lose everything.

# Create new TApp - Staked token amount

The amount of staked tokens set aside to be shared with miners who host the TApp. In the new billing model **Fixed TApp token and dividend payments**, the hosting miners share the profit and risk with the TApp owners. There is no longer any fixed income for miners from hosting when the TApp creator chooses this new billing option. The host needs to use the CML's performance to host a TApp. In return, the miner gets staking TApp tokens which the miner stakes. The host miners are able to get a portion of the consume tip and share in the profits of the TApp. As long as the CML is still hosting the TApp, the staking tokens cannot be sold.

If the miner unhosts the TApp, the performance value will be returned to the CML's remaining performance and the miner's staked tokens will be burned. 


# TApps Topic List

Everyone can create TApps, but the topics (the Youtube or Twitter links) have to be in the sudo list.
Every link can be used by only one TApp. If all links are used by other TApps, you'll have to wait until any of them die or new links are added to the list.

- All topic in the list have to be preapproved by sudo. They must relate to and promote the TEA project on their social media network.

- Anyone can propose new links in our Telegram channel. If it gets approved, the proposer has priority in creating this TApp.

# Staking TApp Tokens

In this new model, the hosting miners share both the profit and the risk with the TApp owners. There is no fixed income from hosting service. The host need to use the CML's performance to host a TApp. In return, they'll get staking TApp tokens. Host miners can receive profit sharing (consuming profit). But as long as the CML is still hosting, the staking tokens cannot be sold.

# TApp Tipping
TApp's using the **Tip Social Influencer** template benefit from "tipping" where **consume** actions of TEA are made into the TApp's bonding curve according to its popularity on social media. To reap these benefits, each TApp will first need to be hosted by enough miners. In epoch 4, there needs to be a minimum of **3** hosting miners before a TApp is running on the network.

Once a TApp using the **Tip Social Influencer** template is running on the TEA network, the tipping logic kicks in as follows:

1. The **start time** is whenever a social TApp became eligible for tipping, or if it's already been tipped before, the last block in which it was tipped. The countdown begins from this **start time** towards the 1000th block after **start time**. The 1000th block from the last **start time** is the block in which the TApp will be tipped out. If the tipping logic crashes, the recovered process will check if the last eligible block to be tipped out was processed or not. If not, it will tip out immediately and then begin the countdown towards the next 1000th tipping block.

2. The tip amount depends on what social network platform the TApp is using. The amounts have been administratively set for epoch 4 as follows:

- YouTube videos earn 100T per new view (10,000T cap per tipping round).
- Reddit posts earn 10T per upvote (1,000T cap per tipping round).
- Twitter retweets earn 1T per retweet (100T cap per tipping round).

"New" is the current number minus the previous number. Previous number is the number when it was at last tipping block.
If the new number is zero or negative, the tip is zero and the current lower number will NOT be recorded as the new "previous" number. The previous number stays unchanged in this instance.

Keep in mind that while these social metrics generally go up they can also go down: Reddit upvotes and Twitter retweets can be withdrawn, and even YouTube views sometimes goes down after their algorithm filters out bot views.
