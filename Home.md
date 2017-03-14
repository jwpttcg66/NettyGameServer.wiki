Welcome to the NettyGameServer wiki!

# NettyGameServer

> 使用netty4.X实现的手机游戏服务器，支持tcp，udp链接，采用protobuf自定义协议栈进行网络通信,支持rpc远程调用,使用protostuff进行rpc协议序列化

- [TCP/UDP-协议栈-格式详解](tcp-udp-bytes-protol)

### 测试用例
启动gameserver类，启动服务器
test下game包，rpc包 启动对应客户端
代码最后通过maven部署


## maven - 打包
- script_path:bin/build.sh
```
cd bin
./build.sh
```

## 部署&启动
- script_path:bin/dist.sh
```
mkdir dist
tar -zxvf netty_game_server_v1.0_20170313_1210.tar.gz -C dist
cd dist
sh launch.sh  start
```


- 作者qq 330258845
- QQ群310158485
