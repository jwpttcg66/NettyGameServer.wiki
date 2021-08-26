Welcome to the NettyGameServer wiki!

# NettyGameServer

> 使用netty4.X实现的手机游戏服务器，支持tcp,udp, http链接，采用protobuf自定义协议栈进行网络通信,支持rpc远程调用,使用protostuff进行rpc协议序列化

## 1. 代码学习研读

- [TCP/UDP-协议栈-格式详解](tcp-udp-bytes-protol)
- [各模块核心代码学习 by zhujin](code-design-learn)

## 2. 使用手册

- [服务器启动](use-start)
- [db使用手册](https://github.com/jwpttcg66/GameShardingDb/wiki)
- [数据字典](dict)

## 3. 实例工程
- [netty-game-server-start](https://github.com/jwpttcg66/netty-game-server-start)
> 这个工程是个早期版本实例。最新版本还没有兼容。

## 4. 测试用例调试

1. 启动服务器
    - 运行game-core模块下com.snowcattle.game.bootstrap 类GameServer

2. 测试用例
    - 运行game-core模块下test下面net.client包


## 5 打包&部署&启动
- path:game-core模块deploy

```
.
├── build.sh  // 打包脚本
├── config
│   └── launch.sh // 启动备份脚本
└── dist.sh //解压build.sh 包并调用启动脚本
```

## 6.源码友情链接
- [ExcelToCode 数据字典生成](https://github.com/youlanhai/ExcelToCode)
- [GameShardingDb 游戏数据库](https://github.com/jwpttcg66/GameShardingDb)
- [GameThreadPool 游戏常用线程池](https://github.com/jwpttcg66/GameThreadPool)
- [game-executor 游戏常用循环调度执行器](https://github.com/jwpttcg66/game-executor)
- [GameCodeGenerate 工具(包含新版本数据字典生成)](https://github.com/jwpttcg66/GameCodeGenerate)
- [redis-game-transaction 事务](https://github.com/jwpttcg66/redis-game-transaction)

## 7.贡献源码&合作&交流
- 作者qq 330258845
- QQ群 310158485
