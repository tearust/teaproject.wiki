Besides public service mining and staking (e.g. remote attestation), users can take part in the TApp ecosystem to make TEA income.
 
1. You can be an investor of a TApp by buying into its bonding curve and investing in the project.
2. You can host a TApp using your mining CML to earn a hosting fee. Just like Amazon charges you a cloud hosting fee, you're paid this fee when your machine works as a miner to provide the cloud infrastructure.

During the mining contest, some TApps will represent a particular YouTube video. A non-playing character (NPC) account will check which YouTube videos had the most increase in views for each day and execute a consume action to benefit these videos' bonding curves commensurate with their increase in views. These regular tipping rounds increase the price as well as the supply of the token. In other words, the tokens you buy for any particular YouTube video's TApp will likely increase the more popular the video becomes. 

When a consumer pays to use this YouTube TApp, the funds will be distributed based on the bonding curve's predefined logic. This also holds true for the expenses, such as paying for hosting fees.

The bonding curve is constantly changing. Every consumption and expense event will make the price (and supply) change a bit.

# TApps List

The [TApps list in your browser wallet](https://wallet.teaproject.org/#/tapps_list) shows all of the TApps on the platform. You will see the **TApp Name** and the **Ticker** symbol for the TApp, as well as columns showing the price and supply of any particular token:

<img width="1170" alt="Screen Shot 2021-08-31 at 5 03 45 PM" src="https://user-images.githubusercontent.com/86096370/131926213-62236847-6304-48d9-9a3a-2dc659f241df.png">

# Total supply
> Total number of tokens currently circulating for the TApp.

_Every TApp has an initial supply once the TApp starts on the platform. How come the supply keeps going up? And why does it sometimes go down?_

Many actions can influence the supply of a TApp's token supply:
- Anyone using the TApp executes a **consume** action that buys and mints tokens on the bonding curve. A portion of the funds goes to the developer while the amount used to fund the reserve, those tokens get distributed to existing token holders.
- Anyone directly **buying** tokens on the bonding curve increases the token supply.
- Th miners hosting the TApp need to be compensated for their time, hardware, and energy costs. These expenses are paid by the TApp by selling some of its tokens on the bonding curve. The TApp token holders will notice a contraction of their token supply any time an expense event is executed by the TApp they've invested in.
- Anyone **selling** their tokens to the bonding curve causes that amount of tokens to be removed from the supply. The money comes directly from the reserve that funds the bonding curve.

# Buy price
> Price at which you can buy the token from the bonding curve.

_How is the price related to the token supply?_

This is the bonding curve used by the TApps:

![](https://miro.medium.com/max/176/1*mKaQYJBvAdLHfjbKZHNBzQ.png)

where **y** is the price and **x** is the supply. The constant **a** is 1 for the buying curve, (1 - **theta**) for the selling curve. The integral

![](https://miro.medium.com/max/174/1*o1np50lmOCanIu-5fcWZPw.png)

is used to calculate the TEA amount for the funding pool and the reserve pool.

# Theta
**Theta** is the percent used to fund the development of the TApp. If **theta** is set at .2 (20%), then 1 - .20 = .8 is used to fund the sell side of the bonding curve (80%). The smaller the number for **theta**, the closer the buy and sell prices are on the bonding curve. For example, a **theta** value of .05 (5%) would mean the sell price is always at 95% of the buy price. But a small **theta** has drawbacks to the creator as they will get less of every buy and consume event.

A large **theta** of, for example, .4 (40%) may seem like a good deal for the creator. They'll receive a large share of every bonding curve buy/consume event directly into their wallet. But a large **theta** makes it less attractive for token holders as they'll get proportionally less tokens as a dividend event on buy and consume events. Additionally, the sell curve will always be below the buy price by 40%, resulting in a possible scenario where nobody wants to invest in the TApp's token. Such a large **theta** value will force investors to wait a long time to ever be profitable.

# Sell price
> Price at which you can sell the token into the bonding curve.

_The bonding curve doesn't need another party to buy when I want to sell my token. What exact mechanism is sending me TEA when I sell the TApp token?_

Unlike traditional order book marketplaces, you don’t need a buyer when you sell your investment token. You’re actually selling it to the bonding curve. The selling price is based on the predefined rule that **the selling curve is a (1 - theta) multiple of the buying curve**. If you buy a token and sell it immediately, you’ll lose **theta** % as it goes to the TApps owners’ funding pool.

![](https://miro.medium.com/max/700/1*eqhPz8WnHke67DY3sU9P-w.png)

# Market cap
> The current sell price multiplied by the number of tokens outstanding.

_How is the market cap calculated?_

The market cap for a bonding curve is calculated as **tokens outstanding** x **sell price of token**. This result gives you the exact amount of funds in total that are in the reserve of the bonding curve.

# TApp Token Strategy
Using your TEA to invest in the bonding curve of TApps is generally a smart investment. If you invest in the correct TApp, it makes much more than the compound interest that you'd earn from holding COFFEE. Of course, if you don’t choose wisely, that will affect your standing on the leader board. That's because your total asset value is calculated based on how many TApp tokens you own multiplied by the current token sell price. Because the market cap of your bonding curve tokens is part of how your assets are evaluated on the leader board, it’s very important to choose your TApps wisely.

> _Is there anything I can do to increase the value of my YouTube TApp tokens?_

Contestants can choose to invest in a YouTube video's TApp token and use their social influence to increase the value of their YouTube TApp investment. They can use curation marketing and their social media influence to pump up the views by sharing the YouTube link and spreading its popularity on social media. Each day the YouTube video with the highest increase in views will have TEA funds sent to it as a consume action.

# TApp Tokens in Wallet Expand on Consume Contract on Expense

> Why do my tokens keep increasing when I didn't even buy anymore?

This is the magic of the bonding curve. The TEA project uses what's called an augmented bonding curve. It supports both "consume" and "expense" actions. Your token supply will increase when there are consume actions for the TApp and decrease when there are expense actions coming from the TApp.

#### Consume Action
When a consumer spends (pays for usage) of a TApp, the TEA they spend is paid into this TApp's operational account. Since the consumer has used the service in exchange for TEA, their transaction is completed. 

The TEA they spend on the TApp is used to buy its TApp token. These newly minted tokens will then be distributed to all token holders, and that is how your token balance increases. Because the person who paid to use the TApp has already received the service already, they won't receive any newly minted tokens for their transaction. 

Investors who own a TApp's token are stakeholders in that app. They're like stock holders own some percentage of the project and receive a dividend every time the TApp is used.

#### Expense Action
On the other hand, when the TApp pays the hosting fee to miners, this is called an "expense". This is the opposite operation of "consume": the TApp will sell the TApp token for TEA to pay for hosting services. The token comes from all TApp token holders, which will cause their token balance to decrease.

There is a chance that a TApp is not popular and cannot earn enough money from consumers to support its payment to miners. In this case, the TApp's token price and total supply will drop to zero. This would be the death of the TApp. Of course, investors lose all of their investment in this scenario so choose your TApp tokens wisely.

#### Daily Consumes in Epoch 4
In epoch 4, the consumer is a non-playing character (NPC) who we'll call the "big boss". The big boss comes around every day to choose the best performing TApps and pays a large amount of TEA to consume proportional to how well they've increased during since the last measuring point. This is called "tipping". The performance is measured by the daily rate of increase in YouTube views or the daily growth in tweets and retweets of a particular Twitter hashtags. The tip will be distributed proportionally to the TApps based on a number blending the biggest net increases as well as the rate of change in YouTube views and Twitter hashtag tweets / retweets.
