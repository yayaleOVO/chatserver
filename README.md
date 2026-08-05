# chatserver
# \# 集群聊天服务器（Cluster ChatServer）

# 

# 基于 \*\*muduo 网络库\*\* 开发的高并发聊天服务器，支持 \*\*Nginx TCP 负载均衡\*\* 集群部署，利用 \*\*Redis 发布-订阅\*\* 实现跨服务器消息同步，\*\*MySQL\*\* 存储用户与群组数据，并提供 \*\*数据库连接池\*\* 提升性能。

# 

# \---

# 

# \## 📚 项目简介

# 

# 本项目是一个仿微信的即时通讯系统，包含\*\*服务端\*\*和\*\*客户端\*\*。服务端采用 Reactor + 线程池模型，网络层与业务层完全解耦；支持单机部署，也支持通过 Nginx 搭建集群，水平扩展服务能力。

# 

# \*\*核心功能\*\*：

# \- 用户注册 / 登录 / 注销

# \- 一对一聊天（离线消息暂存）

# \- 添加好友 / 查看好友列表

# \- 创建群组 / 加入群组 / 群聊

# \- 离线消息存储（个人与群组）

# \- 集群内跨服务器消息路由（基于 Redis Pub/Sub）

# 

# \---

# 

# \## 🛠 技术栈

# 

# | 组件          | 技术选型                                      |

# | ------------- | --------------------------------------------- |

# | 编程语言      | C++11                                         |

# | 网络框架      | muduo（Reactor + 线程池）                     |

# | 序列化协议    | JSON（nlohmann/json）                         |

# | 负载均衡      | Nginx（TCP 反向代理）                         |

# | 消息同步中间件| Redis 发布-订阅                               |

# | 数据库        | MySQL（用户/好友/群组/离线消息）              |

# | 数据库访问    | 原生 MySQL C API + 自定义连接池               |

# | 构建工具      | CMake + Shell 一键编译脚本                    |

# | 开发环境      | Ubuntu 22.04 / VSCode                         |

# 

# \---

# 

# \## 🏗 系统架构设计

# 

# \### 单机架构

# ```

# \[Client] <--TCP--> \[ChatServer] <--> \[MySQL]

# &#x20;                            <--> \[Redis] (可选，用于单机也支持订阅)

# ```

# 

# \### 集群架构（生产环境）

# ```

# &#x20;                 \[Nginx TCP Load Balancer]

# &#x20;                  /          |          \\

# &#x20;       \[ChatServer1]  \[ChatServer2]  \[ChatServer3]

# &#x20;           |               |               |

# &#x20;           +-------> \[Redis Pub/Sub] <------+

# &#x20;           |               |               |

# &#x20;        \[MySQL]        \[MySQL]         \[MySQL]

# ```

# \- \*\*Nginx\*\* 负责 TCP 层负载均衡，将客户端连接分发到多个服务器节点。

# \- \*\*Redis 发布-订阅\*\* 用于节点间消息同步。当某节点收到群聊消息时，将其发布到 Redis 的 `channel(userid)`，其他节点订阅了该 channel 的用户会收到推送。

# \- \*\*MySQL\*\* 各节点共享同一个数据库（或主从），保证数据一致性。

# 

# \### 网络模型

# \- `main loop` 负责监听新连接（`Acceptor`）。

# \- 多个 `sub loop`（线程池，默认4个）负责已连接套接字的读写事件。

# \- 每个 loop 封装 `epoll`，采用 \*\*LT 模式\*\*，配合 muduo 的 `Buffer` 解决 TCP 粘包问题（通过 `length + body` 协议）。

# 

# \---

# 

# \## 📁 项目结构

# ```

# chatserver-master/

# ├── autobuild.sh                 # 一键编译脚本

# ├── CMakeLists.txt               # 顶层 CMake 配置

# ├── include/                     # 公共头文件

# │   ├── server/                  # 服务端头文件

# │   │   ├── chatserver.hpp

# │   │   ├── chatservice.hpp

# │   │   ├── db/                  # 数据库连接池

# │   │   ├── model/               # 数据模型（User, Friend, Group...）

# │   │   └── redis/               # Redis 操作封装

# │   └── client/                  # 客户端头文件（user.hpp, group.hpp, public.hpp）

# ├── src/

# │   ├── server/                  # 服务端源码

# │   │   ├── main.cpp

# │   │   ├── chatserver.cpp

# │   │   ├── chatservice.cpp

# │   │   ├── db/                  # 连接池实现

# │   │   ├── model/               # 数据模型实现

# │   │   └── redis/               # Redis 操作实现

# │   └── client/                  # 客户端源码

# │       └── main.cpp

# ├── thirdparty/                  # 第三方库（json.hpp 等）

# ├── bin/                         # 可执行文件输出目录（编译后生成）

# └── test/                        # 测试文件

# ```

# 

# \---

# 

# \## 🔧 编译与部署

# 

# \### 1. 安装依赖

# 在 Ubuntu 22.04 上执行：

# ```bash

# \# 安装基本开发工具

# sudo apt update

# sudo apt install -y build-essential cmake git

# 

# \# 安装 muduo 网络库（已在之前步骤完成）

# \# 若未安装，请参考 muduo 官方编译指南

# 

# \# 安装 MySQL 开发包

# sudo apt install -y mysql-server libmysqlclient-dev

# 

# \# 安装 hiredis（Redis C 客户端）

# sudo apt install -y libhiredis-dev

# 

# \# 安装 Redis 服务（用于集群消息同步）

# sudo apt install -y redis-server

# sudo systemctl start redis

# sudo systemctl enable redis

# ```

# 

# \### 2. 编译项目

# 进入项目根目录，执行一键脚本：

# ```bash

# cd \~/桌面/chatserver-master

# chmod +x autobuild.sh

# ./autobuild.sh

# ```

# 编译成功后，可执行文件位于 `bin/` 目录：

# \- `ChatServer`：服务端

# \- `ChatClient`：客户端

# 

# \### 3. 初始化数据库

# 导入提供的 `chat.sql` 脚本（需先创建 `chat` 数据库）：

# ```bash

# mysql -u root -p123456 -e "CREATE DATABASE IF NOT EXISTS chat;"

# mysql -u root -p123456 chat < chat.sql

# ```

# （请根据实际密码修改）

# 

# \### 4. 启动服务端

# ```bash

# cd bin

# ./ChatServer 127.0.0.1 6000   # 单机测试

# ```

# 若部署集群，则每个节点监听不同端口（如 6000、6001...），并在 Nginx 配置中统一代理。

# 

# \### 5. 启动客户端

# 另开终端：

# ```bash

# cd bin

# ./ChatClient 127.0.0.1 6000   # 连接服务端

# ```

# 客户端支持交互式命令，输入 `help` 查看所有命令。

# 

# \---

# 

# \## 📝 客户端使用指南

# 

# \### 登录与注册

# \- 启动客户端后，首页显示菜单：

# &#x20; ```

# &#x20; 1. login

# &#x20; 2. register

# &#x20; 3. quit

# &#x20; ```

# \- 注册需输入用户名和密码，成功返回分配的 `userid`。

# \- 登录需输入 `userid` 和密码，登录成功后进入主聊天界面。

# 

# \### 主聊天命令（登录后）

# | 命令格式                              | 说明                       |

# | ------------------------------------- | -------------------------- |

# | `help`                                | 显示所有命令               |

# | `chat:friendid:message`               | 向好友发送私聊消息         |

# | `addfriend:friendid`                  | 添加好友                   |

# | `creategroup:groupname:groupdesc`     | 创建群组                   |

# | `addgroup:groupid`                    | 加入群组                   |

# | `groupchat:groupid:message`           | 发送群聊消息               |

# | `loginout`                            | 注销（下线）               |

# 

# 登录成功后，客户端会显示当前用户的好友列表和群组列表，并自动拉取离线消息。

# 

# \---

# 

# \## 🧪 性能优化与压测

# 

# \- \*\*文件描述符限制\*\*：修改 `/etc/security/limits.conf`，设置 `nofile` 为 65535。

# \- \*\*线程数调整\*\*：`ChatServer::setThreadNum(4)`，可根据 CPU 核心数调整。

# \- \*\*数据库连接池\*\*：自定义连接池，减少频繁建立/断开开销。

# \- \*\*压测工具\*\*：使用 `jmeter` 或自定义多线程客户端模拟并发连接，观察 CPU/内存/网络占用，调整 Nginx 负载策略。

# 

# \---

# 

# \## 📌 项目难点与解决方案

# 

# | 难点                         | 解决方案                                                                 |

# | ---------------------------- | ------------------------------------------------------------------------ |

# | \*\*TCP 粘包/半包\*\*            | 采用 `length + body` 协议，muduo 的 `Buffer` 通过 `readInt32` 读取长度后截取完整消息。 |

# | \*\*跨服务器消息路由\*\*         | 使用 Redis 发布-订阅，用户登录后订阅 `channel(userid)`，群聊消息发布到所有群成员 channel。 |

# | \*\*高并发下数据库瓶颈\*\*       | 引入连接池，复用 MySQL 连接；对热点表（如 `user`）建立索引。             |

# | \*\*客户端异常断开\*\*           | 服务端定期检测 `TcpConnection` 状态，若断开则清理 `\_userConnMap` 并更新用户状态为 `offline`。 |

# | \*\*集群状态一致性\*\*           | 用户状态（online/offline）存储在 MySQL 中，各节点通过 Redis 通知状态变更，保证全局一致。 |

# 

# \---

# 

# \---

# 

# \## 📜 许可证

# 

# 本项目仅供学习交流使用，未经授权不得用于商业用途。

# 

# \---

# 

# \## 🙏 致谢

# 

# \- \[muduo 网络库](https://github.com/chenshuo/muduo) – Chen Shuo

# \- \[nlohmann/json](https://github.com/nlohmann/json) – 优雅的 JSON 库

# \- Redis / MySQL 社区

# 

# \---

# 

