# Assetrix test run on Arbitrum Sepolia: mint, split, redeem, close, vote

I am an Early Birds participant. #AssetrixEarlyBirds

Test wallet: 0xe1996e8e69170c9d88302691e5e0aa5b88584fdc
![Holder account showing my test wallet address](screenshot.jpg)

Network: Arbitrum Sepolia (chain ID 421614). Everything below is testnet; nothing has value.

## What I expected

From the Assetrix testnet guide (https://assetrix.org/testnet/guide/) and FAQ (https://assetrix.org/faq/): test gas comes from a public faucet; test stablecoins come from the holder account itself, 10,000 per press. Depositing creates a position holding ASTRX at the entry mint price, minus the issuance fee. Splitting divides a position into equal parts. Redeeming a part returns its collateral in full with no fee. Closing hands the position's ASTRX to my address and adds voting credits. Voting with credits burns nothing.

## What I did, step by step

1. Took 0.002 test ETH from a public Arbitrum Sepolia faucet. https://sepolia.arbiscan.io/tx/0x5055a28cce27ccdef387bb4aeec9c104757c363f33384016685594a5e2dbd996
2. In the holder account (https://assetrix.org/account/) took test funds: 10,000 tUSDC and the other test currencies. https://sepolia.arbiscan.io/tx/0x37da6f124f53d79791742fe9bf74281f9f0b69b0e195939bb81e015123e2c267
3. Mint screen: chose tUSDC, amount 1,000. The screen showed mint price $0.05044 and said the position would hold 19,527 ASTRX. First signature approved exactly 1,000 tUSDC (not unlimited). https://sepolia.arbiscan.io/tx/0xea8c8867fc92c1b0bc2c3607e6054202579ca05bf6115ff72b5f480a67649754
4. Deposit and mint created Position #68 holding 19,527 ASTRX, collateral held 985.18 tUSDC. https://sepolia.arbiscan.io/tx/0x9a44fcf8fdf1cc1b720d7ff48121f2f559b16bd0336694076e305c780d52e72a
5. Split Position #68 into 2 equal parts of 492.59 tUSDC each, 9,763 ASTRX behind each. https://sepolia.arbiscan.io/tx/0x1899759485f67d606bd4e6efbe371c8a3eb483e654a0baba146856723ef376bd
6. Redeemed the first part; the collateral came back to my address in full, no fee. https://sepolia.arbiscan.io/tx/0x829c3cd90646f422bba5e02f3e5ced85b1fa90f0e2873419094a548e13745ff5
7. Closed the second part (Position #70) into tokens: 9,763 ASTRX issued to my address and 9,763 voting credits added. The screen said closing raises the backing, so no dilution fee. https://sepolia.arbiscan.io/tx/0x15e59bf795957d6b183b0fc2c91ad5344be6ca338ec7d35682d3332ed3e5e6cd
8. Voted on the open question (transfer fee) for the rung in force, 0.0382%, with weight 10 credits. Credits burn nothing, as documented. https://sepolia.arbiscan.io/tx/0x228492f4dd6e04d91b5d7445dda88cde4f49384ddeb239ccf3802c20e1e59dc5

## What I got vs what I expected

Everything matched the documents. Deposit 1,000 tUSDC became a position with 985.18 tUSDC collateral held; the difference is the issuance fee the mint screen disclosed before signing. Redeem returned collateral whole. Close gave exactly the 9,763 ASTRX and 9,763 credits the Positions screen promised. The vote confirmation said 10 credits went to that cell, and the cycle total for 0.0382% rose from 30.00 to 40.00.

## Convenient / less convenient

Convenient: the holder account reads every figure from the contract and states the outcome before each signature; test funds are one press; each step ends with an explorer link. Less convenient: the three faucets named in the guide all needed a mainnet ETH balance or failed to load, so I used another public faucet; the wallet approval screen defaulted to an amount I had to type myself.

Result: full route completed on Arbitrum Sepolia, no mismatch found between behaviour and documents.
