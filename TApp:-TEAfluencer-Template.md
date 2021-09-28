# TApp TEAfluencer Template
TApp's using the **TEAfluencer Social Influencer** template benefit from "tipping" where **consume** actions of TEA are made into the TApp's bonding curve according to its popularity on social media. To reap these benefits, each TApp will first need to be hosted by enough miners. In epoch 4, there needs to be a minimum of **3** hosting miners before a TApp is running on the network.

Once a TApp using the **TEAfluencer Social Influencer** template is running on the TEA network, the tipping logic kicks in as follows:

1. The **start time** is whenever a social TApp became eligible for tipping, or if it's already been tipped before, the last block in which it was tipped. The countdown begins from this **start time** towards the 1000th block after **start time**. The 1000th block from the last **start time** is the block in which the TApp will be tipped out. If the tipping logic crashes, the recovered process will check if the last eligible block to be tipped out was processed or not. If not, it will tip out immediately and then begin the countdown towards the next 1000th tipping block.

2. The tip amount depends on what social network platform the TApp is using. The amounts have been administratively set for epoch 4 as follows:

- YouTube videos earn 100T per new view (10,000T cap per tipping round).
- Reddit posts earn 10T per upvote (1,000T cap per tipping round).
- Twitter retweets earn 1T per retweet (100T cap per tipping round).

"New" is the current number minus the previous number. Previous number is the number when it was at last tipping block.
If the new number is zero or negative, the tip is zero and the current lower number will NOT be recorded as the new "previous" number. The previous number stays unchanged in this instance.

Keep in mind that while these social metrics generally go up they can also go down: Reddit upvotes and Twitter retweets can be withdrawn, and even YouTube views sometimes goes down after their algorithm filters out bot views.