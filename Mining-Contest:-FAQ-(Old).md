This an FAQ for the TEA Project's mining contest. You can find the latest rules on our [Telegram](https://t.me/teaprojectorg).

#### How are the assets evaluated?
The leader board calculation is as follows:
Your total T currency + value of your TApp tokens - Genesis loan debt.
The winners will be those with the highest value of assets in their wallet at the end of the epoch.

#### How many winners will be chosen per epoch?

The winning contestants will be everyone who has earned more in assets beyond a certain cutoff point. The cutoff point will be selected in such a way that there will be multiple winners but not everybody who enters the contest will win. For example, in epochs 3 - 5, the cutoff was set at the top 20 finishers.

Once the mining contest moves to a continuous model where assets rollover, there will no longer be a cutoff. Contestants can trade in their assets at set intervals during the contest or choose to rollover their assets into the next period.

#### How do you distribute the award?

At the end of each epoch, the winners will be sent a proportion of the USDT award amount in proportion to the overall asset value of all the winners: individual's total asset value / total overall asset value of all winners.

When we distribute USDT to the winners, winners are responsible for gas fee; if winning USDT amount is smaller than the gas fee, no USDT will be distributed.

Starting with epoch 3, we have begun distributing rewards using the Binance Smart Chain. This makes gas costs negligible (usually less than $.25) but will require contestants to switch their wallets to the Binance Smart Chain network to receive their USDT reward. The contract address of USDT on BSC is 0x55d398326f99059ff775485246999027b3197955

#### Each contest lasts for one epoch - how long is an epoch?

Approximately 2 weeks. The epochs during contests are accelerated to last 14 days with an accelerate block schedule of 10 blocks every minute. The total number of blocks during the contest epoch is 14 (days) * 24 (hours) * 60 (minutes) * 10 (blocks per minute).

If there are any major problems/bugs, we may adjust the end time.

#### Is every epoch the same length?

Every epoch will be adjusted in length to optimize the business model for miners.

#### Why do you need my ERC20 address?

The contest awards are distributed in USDT to your ERC20 address. This is the same address that is used on the Binance Smart Chain, the network we use to distribute the USDT rewards.

#### Do I need to use my email address for verification?

Yes an email is a required field on the signup form. This is also how you'll be notified if you're among the winners.

#### After an epoch, let's say my share of the award is calculated to be less than 1 USDT, do I still get the award?

Your award amount is net of the gas fee to send you your reward. If gwei is low enough, you will still get something it even if your due reward is less than 1 USDT.

#### Is there any front runners? how can we start at the same time to be fair?

There will be no front running - every contestant gets allotted the same number of seeds and all contestants can begin mining & staking as soon as the epoch starts.

#### What is the address for the hosted TEA browser wallet?

You can access the hosted wallet and see the assets in your account by going to https://wallet.teaproject.org . You can also host the wallet locally [using these instructions](https://github.com/tearust/tea-docs/blob/main/FAQ/Running_the_Wallet.md).

#### My bot army is going to pwn this contest!

We reserve the right to blacklist contestants that try to cheat using multiple accounts, etc. Please keep in mind that you're being rewarded for testing our mining setup and we ask that you strategize using a single miner account so we can get useful data.

#### Are the TEA and CML in the contest real tokens?

No, they are part of the simulation. CML and TEA during the competition should be thought of as "contest CML" and "contest TEA" which have no relation to mainnet CML or TEA. Even though these two coins are fictitious for the purposes of our mining contest, the USDT rewards at the end of the contest are real.

#### Are the mining machines real?

No they are simulated. But starting in epoch 5, we will require miners to secure an actual machine to participate as a miner in the contest. Contestants not able to secure mining hardware can still stake their CML to mining machines to share in the profit.

The TEA Project requires mining machines to have TPM chips on-board and run a specially designed NixOS. At this early stage, you cannot use your existing PC for mining even though your PC already has a TPM chip on the motherboard. Initially, AWS Nitro will be the first approved mining machine. The next available will be IoT mining machines such as a customized Raspberry Pi.

#### A page I had bookmarked is now missing?
Because epochs change, some information in the wiki is no longer relevant and becomes outdated. In an effort to keep the wiki useful, we will delete these pages from the wiki though you may find some of them still in [our archive](https://github.com/tearust/teaproject/issues/106).
