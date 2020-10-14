## 测试目的
Crust Cloud是基于Crust 去中心化存储协议构建的功能平台。目前集成了加密钱包、质押和云存储等功能，后期也将开放对数据市场和更多应用的支持。
本次测试将会结合链的底层协议，比如：工作量报告、担保额度、存储订单、存储奖励等基本协议模块，结合Crust Cloud应用端，进行从底层协议到上层服务的联动，阶段性的反馈Crust协议落地的可行性。


## 测试限制

由于网络和Crust Cloud 应用还在测试阶段，本次测试进行了如下限制：

1，用户文件大小限制在100M；

2，用户存储订单有效期为3天；

3，用户如果换设备登录Crust Cloud，之前存储的文件记录将不会显示；

4，考虑到测试网节点数量较少，每个用户每天最多能进行10次存储和下载操作；

5，本次测试采用白名单机制，参与测试者需要上[Crust APPS](http://apps.crust.network/)创建账户，并添加 Crust 小助手@小脆皮的微信号（ID：crust_kele）或者扫面文末的小脆皮的二维码，回复“测试”，即可添加白名单。在用户被添加白名单并获得了测试币之后，可以在Crust Cloud上导入账号并使用Crust Cloud 功能；

![](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/maxwell/CrustCloud/wechat.png)

## 注意事项

1. **当前Crust Cloud运行在Crust Network的测试网上，网络不稳定，功能也在持续迭代中，请勿存储重要文件。**
2. **当前测试网阶段不会产生实际的经济效应和收益。**
3. **常见的问题如：备份，节点选择，收费标准等，我们有相应的设计和计划，将在后续版本陆续推出。**

## 常见问题和说明

**1、文件共享是一个常见的云存储场景，Crust是否可以支持文件共享链接？**

回答：
是的。下一版本的Crust Cloud将会推出文件分享链接以及提取码的功能。

**2、CrustCloud未来是否可以支持隐私文件的存储？**

回答：

会。在下一版本的Crust Cloud将会推出隐私空间功能，在隐私空间中的文件将会加密上传，任何人都无法获得明文件。
进一步的，我们计划在主网上线前后，升级Crust底层协议，使得节点可以支持TEE层面的数据确权和加密，做到用户隐私全链路的保护。

**3、CrustCloud存储的过程中，文件是否被分片存储了？文件是否有冗余和备份？**

回答：

关于备份问题。Crust存储市场已经支持了备份订单。未来Crust Cloud将会加入自动选择节点并发起多路副本的功能。

关于分片（Sharding）问题。一般分布式文件系统如FastDFS以及IPFS的IPFS Cluser，都支持集群内的分片。Crust Network目前兼容了FastDFS和IPFS文件协议，可以高效的支持节点的单点形态和集群形态。进一步的，Crust Network已经支持了分片存储订单，未来Crust Cloud将会相应地支持分片功能，通过发起分片存储订单，来支持大文件跨节点的分片存储。

**4、Crust底层是否用到了IPFS？是否支持了多点服务？**

回答：
IPFS目前已经用在矿工内部存储上，而IPFS的外部路由功能尚未在Crust网络中开启。主要原因是IPFS目前相对大型互联网生态来说尚不够稳定，Crust团队会密切关注IPFS的开发进度。
关于多点下载服务，除了IPFS协议栈外，一些P2P的协议都有很好的支持，我们会密切关注和评估这些协议，并在未来进行兼容升级。
现阶段的Crust团队主要聚焦在更加底层的存储证明上。

## 下载链接

[**Window 10**](https://crust-data.oss-cn-shanghai.aliyuncs.com/crust-cloud/beta/release/Crust%20Cloud%20beta_V0.0.5_setup.exe)

[**Mac OS**](https://crust-data.oss-cn-shanghai.aliyuncs.com/crust-cloud/beta/release/Crust%20Cloud%20beta_V0.0.5_setup.dmg)

## 使用手册

[Crust Cloud 使用手册](https://github.com/crustio/crust/wiki/Crust-Cloud%E4%BA%A7%E5%93%81%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)
