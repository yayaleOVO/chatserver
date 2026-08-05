# 集群聊天服务器（Cluster ChatServer）

基于 **muduo 网络库** 开发的高并发聊天服务器，支持 **Nginx TCP 负载均衡** 集群部署，利用 **Redis 发布-订阅** 实现跨服务器消息同步，**MySQL** 存储用户与群组数据，并提供 **数据库连接池** 提升性能。


## 📚 项目简介

本项目是一个仿微信的即时通讯系统，包含**服务端**和**客户端**。服务端采用 Reactor + 线程池模型，网络层与业务层完全解耦；支持单机部署，也支持通过 Nginx 搭建集群，水平扩展服务能力。

**核心功能**：
- 用户注册 / 登录 / 注销
- 一对一聊天（离线消息暂存）
- 添加好友 / 查看好友列表
- 创建群组 / 加入群组 / 群聊
- 离线消息存储（个人与群组）
- 集群内跨服务器消息路由（基于 Redis Pub/Sub）

## 🛠 技术栈

| 组件 | 技术选型 |
|------|----------|
| 编程语言 | C++11 |
| 网络框架 | muduo（Reactor + 线程池） |
| 序列化协议 | JSON（nlohmann/json） |
| 负载均衡 | Nginx（TCP 反向代理） |
| 消息同步中间件 | Redis 发布-订阅 |
| 数据库 | MySQL（用户/好友/群组/离线消息） |
| 数据库访问 | 原生 MySQL C API + 自定义连接池 |
| 构建工具 | CMake + Shell 一键编译脚本 |
| 开发环境 | Ubuntu 22.04 / VSCode |


- **Nginx** 负责 TCP 层负载均衡，将客户端连接分发到多个服务器节点。
- **Redis 发布-订阅** 用于节点间消息同步。当某节点收到群聊消息时，将其发布到 Redis 的 `channel(userid)`，其他节点订阅了该 channel 的用户会收到推送。
- **MySQL** 各节点共享同一个数据库（或主从），保证数据一致性。

### 网络模型

- `main loop` 负责监听新连接（`Acceptor`）。
- 多个 `sub loop`（线程池，默认4个）负责已连接套接字的读写事件。
- 每个 loop 封装 `epoll`，采用 **LT 模式**，配合 muduo 的 `Buffer` 解决 TCP 粘包问题（通过 `length + body` 协议）。

## 🔧 编译与部署

### 1. 安装依赖

在 Ubuntu 22.04 上执行：

```bash
# 安装基本开发工具
sudo apt update
sudo apt install -y build-essential cmake git

# 安装 MySQL 开发包
sudo apt install -y mysql-server libmysqlclient-dev

# 安装 hiredis（Redis C 客户端）
sudo apt install -y libhiredis-dev

# 安装 Redis 服务
sudo apt install -y redis-server
sudo systemctl start redis
sudo systemctl enable redis

cd ~/桌面/chatserver-master
chmod +x autobuild.sh
./autobuild.sh

mysql -u root -p123456 -e "CREATE DATABASE IF NOT EXISTS chat;"
mysql -u root -p123456 chat < chat.sql

cd bin
./ChatServer 127.0.0.1 6000

cd bin
./ChatClient 127.0.0.1 6000

## 🧪 性能优化

- **文件描述符限制**：修改 `/etc/security/limits.conf`，设置 `nofile` 为 65535
- **线程数调整**：`ChatServer::setThreadNum(4)`，可根据 CPU 核心数调整
- **数据库连接池**：自定义连接池，减少频繁建立/断开开销
- **压测工具**：使用 `jmeter` 或自定义多线程客户端模拟并发连接


## 📌 项目难点与解决方案

| 难点 | 解决方案 |
|------|----------|
| **TCP 粘包/半包** | 采用 `length + body` 协议，muduo 的 `Buffer` 通过 `readInt32` 读取长度后截取完整消息 |
| **跨服务器消息路由** | 使用 Redis 发布-订阅，用户登录后订阅 `channel(userid)`，群聊消息发布到所有群成员 channel |
| **高并发下数据库瓶颈** | 引入连接池，复用 MySQL 连接；对热点表建立索引 |
| **客户端异常断开** | 服务端检测 `TcpConnection` 状态，断开则清理 `_userConnMap` 并更新用户状态为 `offline` |
| **集群状态一致性** | 用户状态存储在 MySQL 中，各节点通过 Redis 通知状态变更 |
