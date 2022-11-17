# Problem
Inspired by [PageRank](https://en.wikipedia.org/wiki/PageRank), aka a trillion-algorithm made-up Google's Success, Octan Labs wants to build a similar system in Web3 space, namely Reputation Ranking System to helps
- Unify user data & reputation on multiple chains, then provides efficient metrics for new projects to target, acquire & incentivize potential users 
- Recognize all stakeholders, users & contributors by both staking & reputation weights, making DAOs more decentralized & democratic 
- Provide credit scoring to unleash under-collateral crypto lending.

# Preliminary concepts:
Octan Labs utilizes [Graph Theory](https://en.wikipedia.org/wiki/Graph_theory) to study and extract insights over accounts and transactions on various blockchains.
- A node means an account (or public address) on a blockchain. It may be a personal account or a contract address.
- An edge indicates one or many directed transactions from account A to account B. 
- A (directed) graph consists of nodes and edges, presenting transactions among accounts.  

We mainly investigate directed graphs (i.e. sets of transactions between accounts).
- Reputation of an account is its importance within a considered graph.
- Reputation score (or ranking score) of an account is a real, positive number measuring the account's reputation within a considered graph.

# Computation
Based on mathematical ranking algorithms (e.g. PageRank), Octan's Reputation Ranking System (RRS) typically computes reputation scores or ranking scores of all accounts in a certain graph.
Octan Labs defines three schemas when computing reputation scores as followed:
- *Global Reputation or Global Ranking* considers all accounts and transactions on a blockchain, for example, entirely on Ethereum (more than 200 million accounts and multi-billions of transactions between them since the genesis block). However, due to limitation in computing resources, we may restrict to most recently blocks within a deterministic timeframe, for instance, a range of all blocks from 00:00:01' Jan 1st, 2020 to 24:00:00' October 30st, 2022.   Global ranking score represents reputation or importance measurement of an account in the entire blockchain network.
- *Local Reputation* considers subgraphs, i.e. sets of acounts and transactions filtered by specific (localized) criteria, for example, all transactions belonging to a token-contract (e.g. USDT), all accounts and transactions going throught Uniswap protocol or participating in DeFi markets. Local ranking score represents reputation or importance measurement of an account within a subspace of a blockchain network (e.g. DeFi subspace, NFT-game subspace).
- *Personalized Reputation* computes reputation score of accounts relevant to one or many specific accounts, for example, a token-contract (e.g. USDT), to Uniswap protocol or to Axie Infinity game. Pertionalized ranking is similar to but not same as local ranking. It represents reputation or importance measurement of accounts relevant to one or many specific accounts.

All of reputation scores associated with a certain schema is normalized to 1000, i.e. sum of all reputation scores is 1000. 
https://drive.google.com/file/d/12F5FPP6ep_Scif35_Ankfvks67tF51D5/view?usp=sharing
![reputation score flow within Octan's Products](https://user-images.githubusercontent.com/45308207/202169476-6f0259cb-ddcd-479e-80a0-f68f35ba7baa.png)
> Current reputation score flow within Octan's Products

#Experiments
In the following, we provide several reputation ranking computed from data samples on BSC, BTTC, Aurora and Polygon. The folder includes an entire list of ranking scores and Top100 with identity (if any), additional statistics (total transactions, total in-transactions). 
- Reputation Rank on BSC (3.3M transactions): https://drive.google.com/drive/folders/14SvQS9Hhlju0Fghtbb6tw_ofr655zeeP?fbclid=IwAR3KMsKvXVSOz2d2G-BE0IE54WBjCy1SKCKhlj6ilS8wWOEtUB3SHLf6LMU
- Reputation Rank on BTTC (~1.4M transactions, 90k blocks) and Aurora (~60k transactions, 270k blocks):  [https://drive.google.com/drive/folders/1LmCoMSmgsz2Xz-IfELvijTrhNcZcqcDD?usp=share_link](https://drive.google.com/drive/folders/1LmCoMSmgsz2Xz-IfELvijTrhNcZcqcDD?usp=share_link&fbclid=IwAR1J31pj4c3EsPvdClRiJuNfmum9LbQ-jJYohBgsl-x613N6I3pqqHM53TA)
- Reputation Rank on Polygon (~7M transactions, 100k blocks): [https://drive.google.com/drive/folders/1LmCoMSmgsz2Xz-IfELvijTrhNcZcqcDD?usp=share_link](https://drive.google.com/drive/folders/1LmCoMSmgsz2Xz-IfELvijTrhNcZcqcDD?usp=share_link&fbclid=IwAR1tFfa-fdKuBpiBCqYSJa4al6S89fV-xQ2WYvAmsmx9UfFU15xHp2Y6xMM)


