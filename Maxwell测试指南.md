
Crust Network的有奖励测试网Maxwell分为两个阶段，第一阶段主要针对网络节点软件和硬件进行测试，第二阶段加入了节点的服务能力的测试。约100万个CRU将会作为本次测试网的奖励。

在测试网开启前，我们欢迎大家作为节点参与目前正在运行的**无奖励测试网**，从而提前对Crust Network有一定了解。参与Maxwell CC2网络流程请参考[Maxwell
CC2节点手册](https://github.com/crustio/crust/wiki/CRUST--Maxwell-CC2-%E6%B5%8B%E8%AF%95%E7%BD%91%E8%8A%82%E7%82%B9%E6%89%8B%E5%86%8C)。

***注意：节点在当前无奖励测试期间的存储量将不计入有奖励测试阶段，在有奖励测试阶段节点需要重新配置***

***注意：本文档内的所有时间均为北京时间（UTC+8）***
## 测试网硬件配置
请参考[Crust节点硬件Spec](https://github.com/crustio/crust/wiki/Crust%E8%8A%82%E7%82%B9%E7%A1%AC%E4%BB%B6Spec)

## 第一阶段测试

### 测试目的
第一阶段作为软件、硬件测试，主要针对网络中节点机器性能、网络带宽、存储容量进行测试并发放奖励。

### 测试时间
2020年11月中旬 —— 2020年12月上旬

### 奖励规则
测试期间内，我们将根据节点的出块率、工作量报告上报成功率、总存储量三个指标进行积分，并根据全网节点的得分，按比例发放奖励。

### 测试网节点形态

您可以选择单节点加入网络，或局域网内多节点的IDC形态加入网络。

由于出块进程以及存储工作量上报进程对网络稳定性要求比较高，我们推荐您配置固定的公网IP。

#### 单节点形态配置

在单节点形态下，您唯一的节点上需要运行链的进程（Crust Chain）以及存储相关进程（sWorker）。

单节点形态拓扑图如下：
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/maxwell/CrustCloud/1.png)

节点手册将在后续发布。



#### 多节点形态（Recommend）

在多节点形态下，您需要在一台主机上运行链的进程（Crust Chain），同时您可以将存储相关进程（sWorker）横向扩展到多个主机。这也就意味着，您的存储量可以被横向扩展。
多节点形态拓扑图如下：
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/maxwell/CrustCloud/2.png)

节点手册将在后续发布。





## 第二阶段测试

### 测试目的
第二阶段加入了网络中节点服务的稳定性的测试，并按时间累计发放奖励。

### 测试时间
2020年12月上旬 —— 2020年12月下旬

### 奖励规则
测试期间内，我们将根据节点的出块率、订单成功率、服务的可用性以及有效存储量三个指标进行积分，并按比例发放奖励。具体积分规则将在后续公布。


### 测试网节点形态

您可以选择单节点加入网络，或局域网内多节点的IDC形态加入网络。第二阶段与第一阶段测试网最大的区别在于：

    1，节点需要安装一个Gateway，Gateway负责处理文件的调度，并响应来自用户的存储和检索请求；
    2，一个固定的公网IP是节点必须的；

#### 单节点形态

在单节点形态下，您唯一的节点上需要运行链的进程（Crust Chain）、存储相关进程（sWorker）以及一个Gateway。这就意味着，您的存储量被限制在了192T（目前Crust一个sWorker可以携带的存储量限制在192T）
单节点形态拓扑图如下：
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/maxwell/CrustCloud/3.png)

节点手册将在后续发布。

#### IDC形态（Recommend）

IDC形态是我们推荐的，您需要在一台主机上运行链的进程（Crust Chain）以及Gateway，同时您可以将存储相关进程（sWorker）横向扩展到多个主机，这也就意味着您的存储量也可以被扩展，并可以提供更好的存储服务。

IDC形态拓扑图如下：
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/maxwell/CrustCloud/4.png)

节点手册将在后续发布。
