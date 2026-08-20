
# 集群聊天服务器（Cluster ChatServer）

基于 **muduo** 的即时通讯服务端，配套命令行客户端。单机可直接跑；多节点时用 Redis Pub/Sub 做跨服务器消息转发，各节点连同一套 MySQL。

## 功能

- 用户注册 / 登录 / 注销
- 一对一聊天（对端离线则写入离线消息）
- 添加好友 / 查看好友列表
- 创建群组 / 加入群组 / 群聊
- 服务端 Ctrl+C 退出时，把仍为 `online` 的用户重置为 `offline`

## 技术栈（以仓库代码为准）

| 组件 | 实际使用 |
|------|----------|
| 语言 | C++11 |
| 网络库 | muduo（`muduo_net` / `muduo_base`） |
| 序列化 | nlohmann/json（`thirdparty/json.hpp`） |
| 缓存/集群转发 | Redis + hiredis（`127.0.0.1:6379`，无密码） |
| 存储 | MySQL C API（`src/server/db/db.cpp` 每次业务临时建连，**不是连接池**） |
| 构建 | CMake + `autobuild.sh` |

线程模型：`ChatServer` 里 `_server.setThreadNum(4)`，1 个 main loop + 3 个 IO 线程。消息体是 JSON，服务端用 `Buffer::retrieveAllAsString()` 后 `json::parse`，**没有** length+body 粘包协议。

集群：用户登录后订阅 Redis 通道 `userid`；对端不在本进程 `_userConnMap` 但 MySQL 状态为 `online` 时，走 `PUBLISH`。仓库内**没有** Nginx 配置，TCP 负载均衡需自行加。

## 依赖（Ubuntu）

```bash
sudo apt update
sudo apt install -y build-essential cmake git
sudo apt install -y mysql-server libmysqlclient-dev
sudo apt install -y redis-server libhiredis-dev
sudo systemctl enable --now redis-server
