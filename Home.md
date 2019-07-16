1. cosmos/irisnet目前的生产应用中最应该关注的的性能指标都有哪些
1. 性能测试方案以及测试网络拓扑
    1. 多少个Validator node, 都在哪里部署
        * irisnet主网上线前有40个validator全球化部署, 边界向其中5个validator提交tx
    1. 发送请求的client是什么形势: 命令行工具还是直接通过api, 抑或第三方的测试工具
        * 类似tiger的测试工具
    1. client有多少个，都在哪里部署, 这些client都向固定的Validator提交tx吗
        * client与validator在同一个机器, 每个client固定向本地validator发送数据
    1. 测试中发送的一个tx大概多少字节
    1. 一个请求包含多少个tx
        * 1个
    1. 测试持续多长时间
        * 1个小时
    1. 测试过程中区块max tx num多少, 该区块出块时长(被commit后距离上个区块被commit的时间间隔)
        * 一个块不超过2M，一个tx不超过1k，一个块实测1000多个tx，出块间隔6-7秒，平均tps350, 峰值700
1. 测试是通过下面什么协议, 还是3种都测了, 结果分别是什么
    * 用rest测试, 没有用jsonrpc
1. 监控指标（关注的性能指标，区块方面，服务器硬件方面）；
1. 监控工具；
1. 测试数据生成方法；
1. 在过往性能测试中遇到的瓶颈，如何发现的，以及如何解决；
1. 目前cosmos/irisnet已知的系统的性能瓶颈；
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