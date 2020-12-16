
### 如何参与

1. [按照Crust要求配置节点和账号](https://github.com/crustio/crust/wiki/%E8%8A%82%E7%82%B9Spec)

2. [领取测试币用以质押](https://github.com/decloudf/faucet-bot/issues/new/choose)

3. [担保](https://github.com/crustio/crust/wiki/GPoS%E6%8B%85%E4%BF%9D%E6%B5%81%E7%A8%8B)节点以帮助它成为验证人

4. 为您的账户[设置链上身份](https://github.com/crustio/crust/wiki/%E8%AE%BE%E7%BD%AE%E6%82%A8%E7%9A%84%E9%93%BE%E4%B8%8A%E8%BA%AB%E4%BB%BD)

### 奖励发放规则

为了获得测试网奖励，您需要到[Crust APPS](http://apps.crust.network/)上，**将自己的ETH账号绑定到Crust Stash账号**上，奖励将会以ERC20的形式发放到您的ETH账户。

> 注意：请确保您绑定的Stash账号已成为验证人(Validator)或 候选人(Candidate)，否则会导致您无法获得奖励。成为验证人或候选人的具体操作步骤请参考节点配置手册

绑定方式如下：

在[Crust APPS](http://apps.crust.network/)进入"开发者->"交易"，"提交下面的外部信息"选择"Candy"，右边选择"bondETH",在最下方的文本框拷贝您的ETH账户

![](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/maxwell/testrace/bondETH.png)

每隔五天我们将对前五天的积分进行一次统计，并按比例以ERC20的方式发放奖励。总奖励池不低于30万CRU等值奖励，其中**50%为CRU，50%为CRU18**，CRU18是锁定状态的CRU,将会在主网上线后18个月内线性解锁。

### 积分规则

> 注意：最终规则以Crust开发团队公布的公告为准，如有变更请关注公告。

测试期间内，我们将会在每个Era，根据节点的验证人率、工作量上报成功率、总存储量三个指标进行积分累加。
每个Era的积分规则如下：

***```积分 = 存储量 * (1 + 验证人率 * 验证人乘数) * 工作量报告乘数```***

- `存储量`：当前era存储量
- `验证人率`： 截止目前，节点成为验证人Validator的Era数 / 从节点入网到当前总Era数
- `验证人乘数计算方法`：

 | 掉线率 | 验证人乘数 |
  |  ----  | ---- |
  | 0%  | 0.1 |
  | 0% - 1%  | 0.05 |
  | 1% - 2% | 0.0 |
  | 2% - 3% | -0.05 |
  | 3% < | -0.1 |


- `工作量报告乘数计算方法`：
  
  | 工作量上报成功率 | 工作量报告乘数 |
  | ---- | ---- |
  | 大于 99%  | 1 |
  | 大于 98%  | 0.9 |
  | 大于 97%  | 0.8 |
  | 大于 95%  | 0.7 |
  | 小于 95%  | 0.5 |

### 移除不上报存储节点

> 注意：存储节点以及sWorker进程不能随意离线或关闭，**否则会影响工作量上报成功率**。如果需要删除废弃不上报存储节点，可以使用Chill功能：
1. 查询CONTROLLER账户已经绑定的公钥

![](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/maxwell/apps/idbonds_cn.png)

2. 在废弃存储节点上执行一下命令，获得存储节点/sWorker的公钥

```shell
curl http://127.0.0.1:12222/api/v0/enclave/id_info
```

3. 在[Crust APPS](http://apps.crust.network/) 上进行Chill公钥操作

![](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/maxwell/apps/chill_ch.png)

