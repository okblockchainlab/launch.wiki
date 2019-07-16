1. cosmos/irisnet目前的生产应用中最应该关注的的性能指标都有哪些
```
a)	系统内每个节点的块高；
b)	consensus_height：区块高度 
c)	consensus_validators_power：在线的验证人权重
d)	consensus_missing_validators：离线的验证人权重
e)	consensus_byzantine_validators：拜占庭验证人数量
f)	consensus_byzantine_validators_power：拜占庭验证人权重
g)	consensus_rounds：共识状态机所处的 round
h)	p2p_peers：节点所连接的节点的数量
i)	consensus_total_txs：区块链的交易总数
j)	consensus_num_txs：区块中的交易数量
k)	consensus_block_size_bytes：区块大小
l)	mempool_tx_size_bytes：Mempool 中的tx大小
m)	module_stake_bonded_token：绑定的 Token 数量
n)	module_stake_jailed：验证人监禁状态
o)	module_stake_power：验证人投票权
p)	module_gov_proposal_status：链上提议状态
```
1. 监控指标（关注的性能指标，区块方面，服务器硬件方面）
```
a)	系统内每个节点的块高；
b)	CPU、内存、磁盘，网络
c)	一段时间内平均出块时间，一段时间内打包的总TX，一段时间内打包的TX的TPS，每个块包含的TX，交易池包含的tx，块的大小，交易池的大小；
```
1. 监控工具；
```
a)	node exportert监控CPU等应用性能；
b)	prometheus监控区块的性能；
c)	grafana设置报警；
```
1. 测试数据生成方法；
```
a)	这个问题在他们那里不存在，因为他们每个压测客户端只用一个账号，量很少；
```
1. 在过往性能测试中遇到的瓶颈，如何发现的，以及如何解决；
```
a)	性能瓶颈在REST服务，根据反馈，他们测试的性能已经满足了要求，不用优化；
```
1. 目前cosmos/irisnet已知的系统的性能瓶颈；
```
a)	性能瓶颈在REST服务，根据反馈，他们测试的性能已经满足了要求，不用优化；
```
1. 性能测试方案以及测试网络拓扑
    1. 多少个Validator node, 都在哪里部署
        * irisnet主网上线前有40个validator全球化部署, 边界向其中5个validator提交tx
    1. 发送请求的client是什么形势: 命令行工具还是直接通过api, 抑或第三方的测试工具
        * 类似tiger的测试工具
    1. client有多少个，都在哪里部署, 这些client都向固定的Validator提交tx吗
        * client与validator在同一个机器, 每个client固定向本地validator发送数据
    1. 测试中发送的一个tx大概多少字节
        * 不超过1000，实际450-500
    1. 一个请求包含多少个tx
        * 1个
    1. 测试持续多长时间
        * 1个小时
    1. 测试过程中区块max tx num多少, 该区块出块时长(被commit后距离上个区块被commit的时间间隔)
        * 一个块不超过2M，一个tx不超过1k，一个块实测1000多个tx，出块间隔6-7秒，平均tps350, 峰值700
1. 测试是通过下面什么协议, 还是3种都测了, 结果分别是什么
    * 用rest测试, 没有用jsonrpc
1. irisnet和cosmos公链的Sentry node与Validator node 对应关系，一对多？多对多？
    * 两种方案1v:2s, 2v:2s
1. 针对okchain的在aws上的全球化部署有什么建议(许乾提供aws全球部署拓扑图)
    1. 用docker镜像部署，会有哪些潜在问题。
        * irisnet有人用docker部署，目前没有发现性能问题
1. okdex仅仅在香港部署, 能预见到什么潜在问题
1. iris对Tendermint做了哪些修改，这些修改会提高共识速度吗？
    1. 目前irisnet对Tendermint的修改主要是针对升级提案做的修改并没有对共识方面进行优化
1. iris维护x/模块下的升级，看到iris对各个模块做了很多修改，请问如何同步cosmos关于这些模块的升级
    1. 关于同步cosmos的模块升级只能依靠人工review将一些更改添加到自己相应的模块中
1. 关于irisnet测试方面在每个block的tx数量在2000左右时出块时间仍为2s左右
    1. 在配置文件中设置mempool.recheck = false，在每次剔除交易池中已打包入块的交易后不会剩余交易进行recheck，会减少出块间隔。