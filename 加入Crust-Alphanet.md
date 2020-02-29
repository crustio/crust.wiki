> **_NOTE:_**  在你开始探索Crust Alphanet之前，请注意：Alphanet是功能不稳定的测试网络，网络中存储的数据有被擦除的可能。

## 探索Crust测试网

你可以直接查看[Crust浏览器](http://101.132.117.183:8866/#/home)

或者, 你可以从Polka Apps 浏览器接入，接入步骤如下：进入 `settings` 找到`remote node/endpoint to connect to` ,修改它的的值为 `ws://139.196.122.228:6013/` 并保存。

## 角色
Crust Alphanet测试网有四种角色：验证人、候选人、担保人、用户

## 验证人
验证人是Crust网络中打包并生成区块的节点，维护着整个区块链网络。验证人节点需要有存储资源作为担保，并可Staking相应额度的CRU通证，且需要保持在线，所以验证人节点也是一个提供存储资源的节点。参与到网络中的**验证人节点可以获得单独给于打包区块的奖励和区块链每个周期的奖励分成**，且要承担被罚没资产风险。验证人也可以通过存储交易市场出让存储资源获得收益。
要成为验证人，首先需要[成为候选人/验证人](https://github.com/crustio/crust-client#run-validator-node)，并通过竞争获得验证人资格。

## 候选人 
后选人是Crust网络中参与竞争成为验证人，但没有获得验证资格的节点。和验证人节点一样，后选人节点也需要有存储资源作为担保，并可Staking相应额度的CRU通证，且需要保持在线。和验证人节点的区别是，候选人节点不参与生成区块，不能获得单独给于生成区块节点的奖励。候选人节点可以获得区块链每个周期的奖励分成，同时也可以通过存储交易市场出让存储资源获得收益。候选人和验证人并不是固定的，每一个周期它们的身份可能产生变化。主要依据每个周期末节点staking的通证数量，最终由[Phragmenh算法](https://research.web3.foundation/en/latest/polkadot/NPoS/4.%20Sequential%20Phragm%C3%A9n%E2%80%99s%20method.html)决定。

[成为候选人/提名人](https://github.com/crustio/crust-client#run-validator-node)


## 担保人
担保人是Crust网络中为任意一个或者多个节点提供担保的账户。拥有CRU通证的账户都可以成为担保人，可将其CRU作为担保资产。担保人为节点提供担保可以获得担保收入。成为担保人只需登录[Crust区块链浏览器](http://101.132.117.183:8866/#/home)并发起质押。

## 用户
用户是指使用Crust网络资源的购买方，主要指存储和计算资源使用用户。会使用CRU通证或者Crust网络中支持的其它通证资产购买资源和服务。目前官方发布了第一个基于Crust的网盘应用[Crust云盘](https://github.com/crustio/crust/wiki/Crust%E4%BA%91%E7%9B%98%E7%94%A8%E6%88%B7%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)。

## 获得测试网CRU通证
测试网CRU仅用于测试用途，发送请求至邮箱 CrustCommunity@gmail.com 可免费获得CRU。
请求包含：
* Crust测试网账户
* 所属单位
* 通证用途

Crust运营团队将会在申请后的3个工作日内完成CRU分发。

## 测试网的奖励
我们鼓励所有人从最早期开始探索Crust。同时，Crust基金会将会对以下行为作出奖励。
* 找到并提交程序漏洞
* 提出架构或算法改进并被采纳
* 在测试期间提供大量存储空间
  
领取奖励请联系我们：Email: CrustCommunity@gmail.com


## 相关下载

Crust云盘客户端[Linux](http://101.132.117.183:9000/链盘_V0.1.9_setup.AppImage)
[Windows]( http://101.132.117.183:9000/链盘_V0.1.9_setup.exe)
[Mac](http://101.132.117.183:9000/链盘_V0.1.9_setup.dmg)

Crust 节点客户端 [Crust Client](https://github.com/crustio/crust-client) 


[English](https://github.com/crustio/crust/wiki/Join-Crust-Alphanet)
