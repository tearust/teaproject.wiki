# A COFFEE loan is necessary to get started in the mining contest
To redeem your CML coupons and plant your CML into mining machines, you'll need COFFEE and some TEA. To get COFFEE, you'll need to borrow it by taking out a COFFEE loan. To get an initial amount of TEA, you'll need to exchange some of your COFFEE for TEA. 

# COFFEE Loans
You can now borrow COFFEE with some limitations, and you can [convert your borrowed COFFEE into TEA](https://github.com/tearust/teaproject/wiki/TEA-and-COFFEE) at the prevailing exchange rate. But take note that this is a debt: COFFEE has a compound interest rate of 0.02% per 100 blocks (this number is subject to be changed by the DAO.)

![Screen Shot 2021-09-25 at 10 56 57 PM](https://user-images.githubusercontent.com/86096370/134797086-17f5a8af-cc7a-44a2-a4d8-3b99fc0eb225.png)

The COFFEE that you have in your wallet earns a credit interest rate equal to the debt interest rate. 

# COFFEE debt limits
The maximum amount of COFFEE debt you can carry depends on how much your debt is relative to your assets and the block height.

- **debt_cap** = max(0.5 * net_assets, time_based_debt_cap).
- **time_based_debt_cap** = position_or_zero(200,000 - current_block_height) / 10

So your debt cap is determined by two variables:

1. A contestant's net_assets: **(gross assets - debt)**
2. Time.

At the beginning, you'll have the initial debt limit of 20k COFFEE. As time goes by, the time_based_debt_cap drops but your net assets hopefully grow. The max of those two values is your current debt cap.

# COFFEE borrow limit

The debt cap is always checked every time a contestant tries to borrow COFFEE. The formula **max(0.5 * net_assets, time_based_debt_cap)** is checked to see if the contestant's debt is lower than this number. If not, they can't borrow anymore COFFEE. This formula is used up until the block number exceeds 200,000. At that point, which would be the last 2 days of the epoch, the contestant's debt cap is determined solely by using their net assets. If their COFFEE debt doesn't exceed **0.5 * net_assets** , then they'll be able to borrow COFFEE.

# Time line for the debt cap
Contestants can borrow up to 20,000 COFFEE at the very beginning of the epoch. At the contest continues, this debt cap begins to lower.

- At block height 10,000, which would be 16 hours and 40 minutes, it drops to 19,000.
- At block height 20,000, which would be 1 day 9 hours and 20 minutes, it drops to 18,000.
- At block height 30,000, which would be 2 days and 2 hours, the debt cap drops to 17,000.

Let's say a contestant has borrowed 16,500 COFFEE and after a couple days of .02% interest (30,000 blocks) their debt has now reached 17,173 COFFEE. But at block height 30,000 they need to be below 17,000 COFFEE debt.

# Consequences of exceeding the COFFEE debt limit
The most obvious consequence of exceeding the debt limit is that the user won't be able to borrow any more COFFEE. The other consequence is that contestants over their debt limit will receive a penalty every 1000 blocks that affects their standing on the leaderboard.

Every 1000 blocks, the system will check if there's anyone who has exceeded their debt cap. If so, one violation is added in the blockchain for this contestant. On the UI (including the leaderboard), it will show this violation. The next 1000 blocks, it will check again. If contestant is still beyond their debt limit, then a second violation will be levied against them. The violation will turn to a T penalty in the leader board, where 1 violation equals a 10T penalty. 

# COFFEE debt DOES NOT need to be paid off for contestants to be qualified for the final rewards
You will not need to pay off your debt. As long as your debt amount lower than your current debt cap, you are qualified. This means that you don't need to rush and sell your assets for COFFEE at contest-end.
