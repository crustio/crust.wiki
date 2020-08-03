# Crust Maxwell 1.0 User Guide

[中文](https://github.com/crustio/crust/wiki/Maxwell-用户手册)

Maxwell 1.0 is the first public testnet of Crust Network. Everyone can trade, guarantee and store data on the network through testnet tokens, and can also provide storage space to become a network validate node, welcome to join.

## What is Maxwell?

Maxwell can be understood as a pre-test version of Crust Network. This is a stage for testing and optimizing technologies and products.
The purpose is to find and fix possible problems before the Crust mainnet goes live under a certain amount of user testing. Therefore, the public testnet is open to everyone to access and access. Crust's code base is also open source and free. Anyone can install software to experience our network and products.

**Notice**

1. Crust protocol has not yet been fully stabilized and completed, so it may stop running unexpectedly.
2. The Crust Maxwell 1.0 tokens received from official way have no value except to test and experience. But users can get corresponding rewards by submitting bugs or optimized suggestions.

## Overview Features

### 1. Transfer

<center>Entrance 1: Crust Cloud →「Wallet」</center>

![transfer](https://www.showdoc.cc/server/api/attachment/visitfile/sign/4b5a78da415014ae48bdd79efaf3c518?showdoc=.jpg)

<center>Entrance 2: apps.crust.network →「Transfer」</center>

![转账2](https://www.showdoc.cc/server/api/attachment/visitfile/sign/776eb5b2df114c924ce0c0eb781667e3?showdoc=.jpg "转账2")

### 2. Guarantee（GPoS）

The guarantor provides guarantees to one or more nodes in Crust network. Any account with CRU token can become guarantor, use their CRUs as collateral assets to provide guarantees for nodes to obtain corresponding rewards.

<center>Entrance 1：Crust Cloud →「Guarantee」module</center>

![guarantee](https://www.showdoc.cc/server/api/attachment/visitfile/sign/73254d6df0df1169873edbb8a97917bb?showdoc=.jpg)

<center>Entrance 2：apps.crust.network →「Guarantee」</center>

![担保2](https://www.showdoc.cc/server/api/attachment/visitfile/sign/0497d9231b9c36ab2dfe10ddd07c0439?showdoc=.jpg "担保2")

### 3. Storage

Storage users are consumers who use Crust network resources. Currently, storage users need to use CRU tokens to purchase storage resources and services.

<center>entrance：Crust Cloud →「Storage」module</center>

![store](https://www.showdoc.cc/server/api/attachment/visitfile/sign/1f8a3fa8abc42b4f351d62acfcd45cb7?showdoc=.jpg)

### 4.Run a node

Currently, users who provide storage resources can run two kinds of nodes: validators and candidates.

**Validators** are nodes responsible for packaging and generating blocks in Crust network, they maintaining the consensus of the entire blockchain. Validators needs to staking a certain amount of CRU tokens (according to the proportion of the storage resources provided) and needs to stay online. Therefore, validators are also nodes that provide storage resources. Validators participating in the network can obtain block packaging rewards and the dividends for each era cycle. The validator can also obtain income by selling storage resources in the storage market. At the same time, validators have to bear the risk of being slashed.

**Candidates** are nodes in Crust network that participating in competition to become validators, but have not qualified yet. The difference between a candidate and a validator is that the candidate node does not participate in the generation of the block, and cannot receive the reward for block generate. They can get dividends of each era. Candidates can also gain income by selling storage resources in the storage market.

***This document mainly explains how different roles participate in Crust Maxwell 1.0, and provides detailed function introductions and operation instructions.***

## Join to Play

### 4 ways to join

> **_NOTES_**: Before you start, you need to have some testnet token.

1. To be a Validator/Candidate, you need to refer the [Node Setup](https://shimo.im/docs/V6yDpTJgH8TgYwgX).
2. To be a Storage Provider, refer the [Node Setup](https://shimo.im/docs/V6yDpTJgH8TgYwgX)
3. To be a Guarantor, you need to understand what "Guarantee" is and learn the guarantee process.
4. To be a Storage User, you need to download Crust Cloud app, and try the storage functions.

### How to get testnet token?

https://shimo.im/docs/j89RkcXGYWTcw6dP/read

### How to submit bugs/suggestions?

https://shimo.im/docs/vTDx9yVqk6HPtd6P

## Node

### Overall

The Crust Network is composed of nodes that provide storage resources. This part will introduce in detail how to become a node, and how to play different roles to get rewards after becoming a node.

### How to become a node

Please refer the [Node Setup Guide](https://shimo.im/docs/V6yDpTJgH8TgYwgX).

### Roles and glossaries

#### 1. Validator/Candidate

After the node has reported the normal workload according to the [Node Setup Guide](https://shimo.im/docs/V6yDpTJgH8TgYwgX#anchor-gohi)), we can see its Stake Limit. then you can Bond、Stake、Set Guarantee Fee or Receive Guarantee.

- **Bond**  
Users can bond the controller and stash accounts through [CRUST APPs](http://apps.crust.network). It should be noted here that all the initial bonding amount will be pledged to themselves.

![bond](https://www.showdoc.cc/server/api/attachment/visitfile/sign/16613a5a0de5b3eb8dddb1b103477645?showdoc=.jpg)
  
- **Guarantee Fee**  
  Refer to the economic white paper, the guarantee fee is a ratio of the node returning the income to the guarantor. 100% means that the guarantor gets all the stake income, and 80% means that the guarantor can get 80 % of income.

- **Stake limit**  
  During Crust Maxwell 1.0, the stake limit is eassly calculated as: 1TB storage bring map to 88,000 CRU.

- **Reward**：  
  - **Block reward(Validator Only)**  
  At the beginning of each era, new Validators (block producing nodes) will be selected. In Crust Maxwell 1.0, the block reward is 5.073 CRU per era.
  
  - **Stake Reward**  
  All Candidates can get Stake rewards, which will be distributed according to the ratio of their own staking to the total staking. In Crust Maxwell 1.0, the pledge reward is 285.192 CRU per era.

- **Slash**  
  Maxwell's slashing mechanism is same as Kusama. Generally speaking, each session monitors whether the Validator (block-producing node only, Candidate is not affected) is online to punish the penalty. The upper limit of the penalty is 7% of the pledge amount. If in one session, the validator offline rate is less than 10%, them no penalty will be triggered.

#### 2.Storage Provider

After workreport, you need to complete 2 steps to become a Provider:

- **Pledge**  
  The pledge determines the upper limit of the order that the node can accept. Each time an order is received, the pledge will be consumed, and the consumption ratio is 1:1 in Crust Maxwell 1.0. For example, when a node pays a deposit of 100 CRU, the node can only accept storage orders with a total price of 100 CRU.
  ![pledge](https://www.showdoc.cc/server/api/attachment/visitfile/sign/7a5a55726370fd768eb0ae74383f5725?showdoc=.jpg)

- **Register**  
  2 ways to register, register from [Karst](https://shimo.im/docs/V6yDpTJgH8TgYwgX#anchor-ZXoD) or register from [CRUST APPs](http://apps.crust.network)
  ![register](https://www.showdoc.cc/server/api/attachment/visitfile/sign/ebd5e8aa5338f9e8e72f0eff699dc74b?showdoc=.jpg)

After completing the registration, users can get the registration information of the node from the chain, and place an order to send the file to the node.

- **Reward**  
  Storage Provider can get all the reward from the order paid by users.

- **Punishment**  
  In Crust Maxwell 1.0, If node lost a file (in 300 era) :

  - Lost 15 work reports (SLA more than 95%): no punishment;
  - Lost work report number from 15 to 30 (SLA from 90% to 95%): The deposit of the order is deducted by half;
  - More than 30 work report lost, (service availability is less than 90%): all the pledge of the order will be deducted, the order is terminated, and the remaining unlocked amount of the order will be returned to the user;

## Users

As one of the subjects participating in Crust, users play a particularly important role in the entire network. Through operations such as guarantees and storage of orders, users make the network run robustly. At the same time, users will also get corresponding benefits and bring vitality to the network. This section will give detailed operating instructions from the perspectives of becoming a guarantor and becoming a storage user.

### Guarantor

The guarantor is one of core concept of GPOS. The user obtains the corresponding guaranteed income by collateralizing his CRU to the Validator or Candidate.

#### 1. Create accounts

- Create stash account

Select "Accounts" in the left navigation bar, then click "Add account".

![account1](https://www.showdoc.cc/server/api/attachment/visitfile/sign/0348058a0018721f3fbfa7d8bedcc1ee?showdoc=.jpg)

Enter the account name and the password to protect the account, click "Save", the account will be backed up on your device by default.

![account2](https://www.showdoc.cc/server/api/attachment/visitfile/sign/331ba6c0a8e15cee87f2dcc323bbf55c?showdoc=.jpg)

We use the first newly created account TESTACCOUNT as the Stash account. The Stash account is the user's main account, used to manage the user's assets. Some CRUs are required in the account for subsequent operations such as various transactions and asset mortgages.

- Create controller account

Repeat the steps to create another account to create controller account.

![account3](https://www.showdoc.cc/server/api/attachment/visitfile/sign/9e332aa342f7e348094f928fcb129c27?showdoc=.jpg)

You can name the new account as “TEST_CONTROLLER” to remind ourselves that this account will be used as a Controller to manipulate assets. T Some CRUs are required in the account to pay transaction fees for various actions.

#### 2. Get token

Transfer the token to your stash account and controller account,transfer the main fund to stash account for guarantee,the fund in controller account is for pay transactions.

#### 3. Establish a bond relationship

Click "Staking" in the left navigation bar, click "Account actions".
![bond1](https://www.showdoc.cc/server/api/attachment/visitfile/sign/518d5f484cff9790a8b6067f4b10058a?showdoc=.jpg)

Click "Bond" in the upper right corner, and select Stash and Controller accounts accordingly in the pop-up page, fill in the amount of Bond required (the amount here represents the amount allowed to operate on the Controller account), and finally click "Bond".
![bond2](https://www.showdoc.cc/server/api/attachment/visitfile/sign/78ca751b71dd7ad0db4762128fd53a88?showdoc=.jpg)

Since the Bond action involves on-chain operations, it is necessary to unlock the Stash account and consume some fee.
![bond3](https://www.showdoc.cc/server/api/attachment/visitfile/sign/2cc924cce098eab03fb58bf4335d5c4f?showdoc=.jpg)

Finally, Bond is successful, and you can see a new Bond relationship has been created in the page.
![bond4](https://www.showdoc.cc/server/api/attachment/visitfile/sign/ea77d8c40a5d16cfee08ed9c124565d5?showdoc=.jpg)

#### 4. Select Validator or Candidate

Go to "Staking"->"Staking overview", you can view the current status of all validators. Among them, the stake limit is calculated by the storage capacity provided by the node, which represents the upper limit of stake that the node can accept; total stake represents the amount of the node's own stake plus the sum of the amount guaranteed by all guarantors to the node, if the total stake reaches Stake limit, the node cannot receive more stakes and guarantees; the own stake represents the amount that the node stakes to itself; the guarantee fee represents the node guarantee fee ratio, the higher the guarantee fee ratio, the higher the income guarantor obtained by guaranteeing the node; points represents the score obtained by the current era node, which will affect the reward at the end of era.
![staking overview](https://www.showdoc.cc/server/api/attachment/visitfile/sign/cef3fef9f991704c6f0167721c9b0ad3?showdoc=.jpg)

#### 5. Guarantee

In “Account actions” page, Click the function button under the“Bond”butto, click “Set guarantee”.
![guarantee1](https://www.showdoc.cc/server/api/attachment/visitfile/sign/97bb8ba298358369953a07384d7cdb08?showdoc=.jpg)

Select one account from “candidate accounts”, it will move to “guaranteed accounts”list, enter amount to guarantee and click “Guarantee”.
![guarantee2](https://www.showdoc.cc/server/api/attachment/visitfile/sign/bad14829a94cd11b241d69fc84e19740?showdoc=.jpg)

After the end of current era, you can find your guarantee listed in “Staking”-> “Staking overview”page, under the “other stake”list of corresponding validator.
![guarantee3](https://www.showdoc.cc/server/api/attachment/visitfile/sign/6bbbfcc1c4d1290b8ba2866f127b353e?showdoc=.jpg)

The guaranteed income will go to the Stash account by default. But if the node you guarantee is offline or encountered some other mistake, there will be certain penalties impact your guarantee fee.

### Storage User

The storage function is one of the key functions of Crust network. Storage users can store files through storage service provided by Crust nodes by paying a certain amount CRU. For specific operations, please refer to the user manual of the cloud storage application Crust Cloud(*Comming in the mid of August*).