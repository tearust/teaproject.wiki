In epoch 3, there are two new ways to make TEA income besides mining and staking:
1. You can be an investor of a TApp by buying into its bonding curve and investing in the project.
2. You can host a TApp using your mining CML to earn a hosting fee. Just like Amazon charges you a cloud hosting fee, you're paid this fee when your machine works as a miner providing the cloud infrastructure.

For epoch 3, each TApp will represent a particular YouTube video. A non-playing character (NPC) account will check which YouTube video had the most views for each day and execute a consume action on the winning video's bonding curve commensurate with the increase in views. That is for every 1 increase in views, the NPC will pay for 1 TEA worth of tokens as a consume action into the TApp's bonding curve. This action increases the price and supply of the token. In other words, the tokens you buy for any particular YouTube video's TApp will likely increase the more popular the video becomes. 

When a consumer pays to use this YTB TApp, the funds will be distributed based on the bonding curve's predefined logic. This also holds true for the expenses, such as paying for hosting fees.

The bonding curve is constantly changing. Every consumption and expense event will make the price change a little.

# TApps List

The [TApps list in your browser wallet](https://wallet.teaproject.org/#/tapps_list) shows all of the TApps on the platform. You will see the **TApp Name** and the **Ticker** symbol for the TApp. There are four other columns showing the price and supply of any particular token:

<img width="1170" alt="Screen Shot 2021-08-31 at 5 03 45 PM" src="https://user-images.githubusercontent.com/86096370/131926213-62236847-6304-48d9-9a3a-2dc659f241df.png">

# Total supply
> Total number of tokens currently circulating for the TApp.

_Every TApp has an initial supply once the TApp starts on the platform. How come the supply keeps going up? And why does it sometimes go down?_

Many actions can influence the supply of a TApp's token supply:
- Anyone using the TApp executes a **consume** action that buys and mints tokens on the bonding curve. A portion of the funds goes to the developer while the amount used to fund the reserve, those tokens get distributed to existing token holders.
- Anyone directly **buying** tokens on the bonding curve increases the token supply.
- Anyone **selling** their tokens to the bonding curve causes that amount of tokens to be removed from the supply. The money comes directly from the reserve that funds the bonding curve.

# Buy price
> Price at which you can buy the token from the bonding curve.

_How is the price related to the token supply?_
In epoch 3, we use the basic bonding curve of

![](https://miro.medium.com/max/176/1*mKaQYJBvAdLHfjbKZHNBzQ.png)

where **y** is the price and **x** is the supply. The constant **a** is 1 for the buying curve, 0.7 for the selling curve. The integral

![](https://miro.medium.com/max/174/1*o1np50lmOCanIu-5fcWZPw.png)

is used to calculate the TEA amount for the funding pool and the reserve pool.

# Sell price
> Price at which you can sell the token into the bonding curve.

_The bonding curve doesn't need another party to buy when I want to sell my token. What exact mechanism is sending me TEA when I sell the TApp token?_

Unlike traditional order book marketplaces, you don’t need a buyer when you sell your investment token. You’re actually selling it to the bonding curve. The selling price is based on the predefined rule that **the selling curve is 70% of the buying curve**. If you buy a token and sell it immediately you’ll lose 30%. The 30% goes to the TApps owners’ funding pool.

![](https://miro.medium.com/max/700/1*eqhPz8WnHke67DY3sU9P-w.png)

# Market cap
> The current sell price multiplied by the number of tokens outstanding.

_How is the market cap calculated?_

The market cap for a bonding curve is calculated as **tokens outstanding** x **sell price of token**. This result gives you the exact amount of funds in total that are in the reserve of the bonding curve.

# TApp Token Strategy
Using your TEA to invest in the bonding curve of TApps is generally a smart investment. If you invest in the correct TApp, it makes much more than the compound interest that you'd earn from holding COFFEE. Of course, if you don’t choose wisely, that will affect your standing on the leader board. That's because your total asset value is calculated based on how many TApp tokens you own multiplied by the current token price. Because the market cap of your bonding curve tokens is part of how your assets are evaluated on the leader board, it’s very important to choose your YTB TApp wisely.

> _Is there anything I can do to increase the value of my YTB TApp tokens?_

Contestants can choose to invest in a YouTube video's TApp token and then use their social influence to increase the value of their YTB TApp investment. They can use curation marketing and their social media influence to pump up the views by sharing the YouTube link and spreading its popularity on social media. Each day the YouTube video with the highest increase in views will have TEA funds sent to it as a consume action.
