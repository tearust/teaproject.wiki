This an FAQ for the TEA Project's mining contest. You can find the latest rules on our [Telegram](https://t.me/teaprojectorg).

#### How are the assets evaluated?

Your total T currency + your total COFFEE valued in USD + your future one week income (based on mining productivity) - your debt.
This calculation is converted to USD at the current exchange rate and posted to the leader board. The winners will be those with the highest value of assets in their wallet at the end of the epoch.

#### How many winners will be chosen per epoch?

The winning contestants will be everyone who has earned more in assets beyond a certain cutoff point. The cutoff point will be selected in such a way that there will be multiple winners but not everybody who enters the contest will win.

#### How do you distribute the award?

At the end of each epoch, the winners will be sent a proportion of the USDT award amount in proportion to the overall asset value of all the winners: individual's total asset value / total overall asset value of all winners.

When we distribute USDT to the winners, winners are responsible for gas fee; if winning USDT amount is smaller than the gas fee, no USDT will be distributed.

#### Each contest lasts for one epoch - how long is an epoch?

Approximately 2 weeks. If there are any major problems/bugs, we may adjust the end time.

#### Is every epoch the same length?

Every epoch will be adjusted in length to optimize the business model for miners.

#### Why do you need my ERC20 address?

The contest awards are distributed in USDT to your ERC20 address.

#### Do I need to use my email address for verification?

Yes an email is a required field on the signup form. This is how you'll be notified if you're among the winners.

#### After an epoch, let's say my share of the award is calculated to be less than 1 USDT, do I still get the award?

Your award amount is net of the gas fee to send you your reward. If gwei is low enough, you will still get something it even if your due reward is less than 1 USDT. That said, the miners who've accumulated assets past the cutoff point will share in that round's award and it's highly unlikely to ever be that small.

#### Is there any front runners? how can we start at the same time to be fair?

There will be no front running - every contestant gets allotted the same number of seeds and all contestants can begin mining & staking as soon as the epoch starts.

#### What is the address for the hosted TEA browser wallet?

You can access the hosted wallet and see the assets in your account by going to https://wallet.teaproject.org . You can also host the wallet locally [using these instructions](https://github.com/tearust/tea-docs/blob/main/FAQ/Running_the_Wallet.md).

#### My bot army is going to pwn this contest!

We reserve the right to blacklist contestants that try to cheat using multiple accounts, etc. Please keep in mind that you're being rewarded for testing our mining setup and we ask that you strategize using a single miner account so we can get useful data.

#### Are the TEA and COFFEE in the contest real tokens?

No, they are part of the simulation. COFFEE is a fictitious alternative to TEA that you may exchange your tokens into and designed to gauge how well an alternative interest-earning asset would compare to your mining profits. **Note** that the COFFEE interest rate can fluctuate throughout the competition. Even though these two coins are fictitious for the purposes of our mining contest, the USDT rewards at the end of the contest are real though.

#### Are the mining machines real?

No they are simulated. You don't need an actual mining machine to participate in the contest.

The TEA Project requires mining machines to have TPM chips on-board and run a specially designed NixOS. At this early stage, you cannot use your existing PC for mining even though your PC already has a TPM chip on the motherboard. Initially, AWS Nitro will be the first approved mining machine. The next available will be IoT mining machines such as a customized Raspberry Pi.

Setting up AWS Nitro is not only complicated but also expensive. We designed a simulator in our mining contest so that contestants don't need to setup and pay for their mining machines. They only need to click "plant".

In real mining, the wallet is the same but the difference happens right before you click "Plant". There is a terminal in the UI showing the commands that need to be run on your AWS Nitro machine . Of course, you will need to customize your AWS machine setup before you can run the given commands. That will not be the focus of this first stage mining contest and the core setup steps will be explained in detail before we open public mining.

