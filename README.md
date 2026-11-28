# Cloud_Storage

#### 介绍

Cloud_Storage 是一个在 Linux 系统下运行的网络编程练手项目，全部用 C 语言手写，不依赖任何网络框架。
项目一共分五期迭代完成，拆成**客户端**和**服务端**两个独立程序：

- **服务端**：单 `epoll` 事件循环 + 多数据线程，MySQL 保存用户与目录元数据，JWT 做数据通道鉴权，传输线程数可配置、可水平扩展。
- **客户端**：`epoll` 同时监听标准输入和服务端连接，交互式命令行操作远端文件，上传下载带百分比进度。
- **外部依赖只有**：POSIX socket、pthread、MySQL C API、OpenSSL、l8w8jwt。

最终实现的是一个“简化版网盘”：注册登录后每个用户拥有一棵自己的虚拟目录树，可以切目录、列目录、上传、下载、删除文件，文件传输走独立数据端口并有 token 鉴权。

> 需要说明的是：当前分支的客户端指令只有 `cd` / `ls` / `pwd` / `puts` / `gets` / `remove`，**没有“新建目录”**，所以实际可用的只有登录时自动生成的那一个用户根目录。服务端的 `resolveEntry()` 已经把多级路径解析写好了（支持 `/a/b`、`a/../b`、`.`、`..`），补一条 mkdir 指令即可全部放开。

**用它来练什么**

| 序号 | 练习点 | 在本项目中的落点 |
| --- | --- | --- |
| 1 | TCP 粘包 / 半包 | 定长 `command_t` 结构体 + `sendAll` / `recvAll` 循环收发 |
| 2 | 控制通道不被大文件阻塞 | 主连接只走控制消息，文件字节走 `8889+` 数据端口 |
| 3 | 虚拟文件系统怎么存 | MySQL 单表 + `pre_id` 建树 + 路径栈缓存当前目录 |
| 4 | 不活跃连接怎么清理 | 30 格环形队列，每秒推进一格，O(1) 计时与剔除 |
| 5 | 长连接怎么做鉴权 | 主线程签发 JWT(HS512)，数据线程校验后再放行 |
| 6 | 文件去重 | 以内容 SHA1 命名落盘，命中即“秒传” |

**已实现功能**

| 功能 | 说明 |
| --- | --- |
| 注册 / 登录 | 独立于 Linux 系统用户；随机 salt + `crypt()`（SHA-512）加密，库中不存明文 |
| 虚拟目录树 | 每个用户一棵树，支持 `cd` / `ls` / `pwd`；多级路径解析（`/a/b`、`a/../b`、`.`、`..`）已实现，但目前缺 mkdir 指令 |
| 上传 / 下载 | `puts` / `gets`，分块传输、进度显示、断连即退出 |
| 秒传去重 | 服务端按 SHA1 判断内容是否已存在，命中只写元数据，零字节传输 |
| 不活跃踢人 | 30 秒无任何命令即被服务端断开，客户端立即感知并退出 |
| 软删除 | 删除只置 `tomb=1` 并递归标记子孙，数据可恢复 |
| 操作日志 | `syslog` 记录每次操作（tag：`cloud_server`） |
| 优雅退出 | 服务端捕获 `SIGUSR1`，回收数据线程后有序退出 |

---

#### 软件架构

整体是典型的 **C/S 结构**：客户端与服务端通过一条“主连接”通讯，遇到上传下载这类长命令时，再由服务端指路转连到独立的“数据连接”。

```
         +---------------------------------+
         | CLIENT                          |
         | stdin -> epoll -> cmd parser    |
         | short: cd ls pwd remove         |
         | long : puts  gets               |
         +----------------+----------------+
                          |
                          |   TCP :8888  main connection
                          v
+----------------------------------------------------+
|  SERVER  (fork once at startup)                    |
|                                                    |
|  parent : wait(child);  SIGUSR1 -> graceful exit   |
|  child  : single epoll loop (main thread)          |
|     - accept new connection, one MySQL conn each   |
|     - login / signup  (salt + crypt password)      |
|     - short cmd -> handleCd/Ls/Pwd/Remove inline   |
|     - long  cmd -> JWT token + dataPort + cwd      |
|                                                    |
|  data thread 0..N  listen on :8889 .. :(8888+N)    |
|     - verify JWT -> puts / gets file bytes         |
+--------------+--------------------------------+----+
               |                                |
               v                                v
+-----------------------------+  +-----------------------------+
| MySQL   mydb.User           |  | files  sever/test/<sha1>    |
| directory tree metadata     |  | content, dedup by SHA1      |
+-----------------------------+  +-----------------------------+
```

**服务端线程模型**

1. 进程启动先 `fork`：父进程只负责 `wait` 并安装 `SIGUSR1` 处理函数，子进程才是真正的服务器本体（这样可以做到收到信号后有序退出）。
2. 子进程创建 1 个主线程：跑 `epoll`，负责 `accept`、登录注册、短命令、心跳计时。
3. 再创建 `N` 个数据线程（`N = argv[3]`），第 `i` 个监听 `主端口 + 1 + i`，负责上传下载的字节搬运。
4. 每个客户端在主线程里独占一个 MySQL 连接，避免多线程共用句柄的加锁问题。

**客户端模型**

`epoll` 同时注册 `STDIN_FILENO` 和服务端 `sfd`：标准输入可读就解析命令发出去，`sfd` 可读就说明服务端主动断开了（比如被踢），客户端随即打印提示退出。

**通信协议**

客户端与服务端共用同一个定长结构体，靠 `cmd` 字段区分类型：

```c
typedef struct {
    int  cmd;          // 命令类型
    int  len;          // data 的有效长度
    char data[1000];   // 载荷
} command_t;           // 共 1008 字节
```

| `cmd` | 常量 | 方向 | 含义 |
| --- | --- | --- | --- |
| 0 | `CMD_RESPONSE` | 双向 | 普通响应（OK / ERROR / 提示文本） |
| 1 | `CMD_CD` | C→S | 切换目录 |
| 2 | `CMD_LS` | C→S | 列目录 |
| 3 | `CMD_PWD` | C→S | 显示当前路径 |
| 4 | `CMD_PUTS` | C→S | 上传文件 |
| 5 | `CMD_GETS` | C→S | 下载文件 |
| 6 | `CMD_REMOVE` | C→S | 删除文件 / 目录 |

收发统一走 `sendAll` / `recvAll`：内部循环处理短写和 `EINTR`，`recvAll` 约定返回 `1` 成功、`0` 对端关闭、`-1` 出错。

**长命令握手流程（puts / gets）**

```
客户端                              主线程(8888)                数据线程(8889+)
  │  CMD_PUTS / GETS + 文件名 ──────────▶ │
  │                                      │ 签发 JWT token、随机挑一个数据端口、取当前虚拟路径
  │ ◀───── token / dataPort / cwdPath ─── │
  │  connect(dataPort) ──────────────────────────────────────────▶ │
  │  username + token + command + path ──────────────────────────▶ │
  │                                      │                   verifyToken()
  │ ◀──────────────────────── READY / SKIP / TOKEN_ERROR ───────── │
  │  ─────── filesize + 文件内容（上传时先发 SHA1 供秒传判断）─────▶ │
  │ ◀──────────────────────────── OK / ERROR ───────────────────── │
```

---

**数据库设计**

只有一张 `User` 表，同时存“用户根目录行”和“目录 / 文件行”：用 `pre_id` 组成树，用 `path` 冗余完整路径，用 `tomb` 做软删除。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | INT 自增主键 | 节点 id |
| `name` | VARCHAR(50) | 只有“用户根目录行”填用户名，其余为 `NULL` |
| `filename` | VARCHAR(50) | 目录 / 文件名，根目录行为 `NULL` |
| `pre_id` | INT | 父节点 id，根目录行为 `NULL` |
| `path` | VARCHAR(100) | 从用户虚拟根开始的完整路径 |
| `type` | VARCHAR(10) | `dir` / `file` |
| `sha1` | VARCHAR(40) | 文件内容 SHA1（目录为 `NULL`） |
| `tomb` | INT | `0` 正常 / `1` 已删除 |
| `password` | VARCHAR(128) | 密码密文（crypt 结果） |
| `salt` | VARCHAR(30) | `$6$xxxxxxxx$` 形式的盐 |

建表语句见 `sever/schema.sql`：

```sql
CREATE TABLE IF NOT EXISTS User (
    id       INT AUTO_INCREMENT PRIMARY KEY,
    name     VARCHAR(50)  NULL,
    filename VARCHAR(50)  NULL,
    pre_id   INT          NULL,
    path     VARCHAR(100) NULL,
    type     VARCHAR(10)  NULL,
    sha1     VARCHAR(40)  NULL,
    tomb     INT          NULL,
    password VARCHAR(128) NOT NULL,
    salt     VARCHAR(30)  NULL,
    UNIQUE KEY uq_name (name)
);
```

**目录结构**

```
cloud_-storage/
├── client/                 # 客户端
│   ├── main.c              # 入口：连接 + epoll 同时监听 stdin 与服务端
│   ├── login.c             # 登录 / 注册交互
│   ├── protocol.c/.h       # 协议打包、sendAll/recvAll、命令收发
│   ├── command.c/.h        # cd/ls/pwd/puts/gets/remove 的具体实现
│   ├── funcsend_recv.c/.h  # stdin 命令分发
│   └── Makefile
├── sever/                  # 服务端（目录名拼写就是 sever）
│   ├── main.c              # 入口：fork + epoll + 心跳 + 命令分发
│   ├── login.c/.h          # 注册 / 登录、salt 生成
│   ├── command.c/.h        # 虚拟文件系统核心：路径解析、秒传、软删除
│   ├── protocol.c/.h       # 与服务端保持一致的协议实现
│   ├── datathread.c/.h     # 上传下载线程（校验 JWT 后读写文件）
│   ├── encodingtoken.c/.h  # JWT HS512 签发与校验
│   ├── idleTimer.c/.h      # 30 秒不活跃环形队列
│   ├── epollsimple.c/.h    # epoll add / del 封装
│   ├── initTcp.c/.h        # socket / bind / listen 封装
│   ├── clientInfo.h        # 单个客户端会话结构体
│   ├── function.h          # 公共头 + ARGS_CHECK / ERROR_CHECK 宏
│   ├── logrecord.h         # syslog 日志宏
│   ├── schema.sql          # MySQL 建表脚本
│   ├── taskQueue.c / threadpool.c / workFunction.c  # 第三期线程池，当前主链路未启用
│   ├── test/               # 文件内容落盘目录（按 SHA1 命名）
│   └── Makefile
├── docs/
│   └── development_log.md  # 开发日志（第三期 / 第四期）
└── history_versions/       # 2.0 / 3.0 历史版本留档
```

> 注意：仓库默认分支是 `client`，里面只有客户端代码；服务端在 `master` 分支。另外服务端目录名拼写是 `sever` 而不是 `server`，命令里请照着写。

---

#### 安装教程

以下命令以 **Ubuntu / Debian** 为例（CentOS / Rocky 把 `apt` 换成 `dnf`，包名换成 `mariadb-devel openssl-devel libxcrypt-devel`）。

**1. 安装编译依赖**

```bash
sudo apt update
sudo apt install -y build-essential git cmake \
                    libmysqlclient-dev libssl-dev libcrypt-dev \
                    mysql-server
```

**2. 编译安装 l8w8jwt（服务端 JWT 库）**

```bash
git clone https://github.com/GlitchedPolygons/l8w8jwt.git
cd l8w8jwt
cmake -B build -DCMAKE_BUILD_TYPE=Release
sudo cmake --build build -j"$(nproc)" --target install
sudo ldconfig
cd ..
```

**3. 下载代码（一定要切到 master 分支）**

```bash
git clone https://github.com/Lyz070603-cmd/cloud_-storage.git
cd cloud_-storage
git checkout master
```

**4. 初始化数据库**

```bash
sudo systemctl enable --now mysql

sudo mysql -e "CREATE DATABASE IF NOT EXISTS mydb DEFAULT CHARSET utf8mb4;"
sudo mysql mydb < sever/schema.sql
```

**5. 修改代码里的数据库账号密码**

源码里硬编码了 `localhost / root / Lyz610831 / mydb` 这套连接串，一共 3 处，部署前务必换成自己的：

```bash
grep -rn "Lyz610831" sever/            # 先确认有哪几处
sed -i 's/Lyz610831/你的真实密码/g' sever/main.c sever/datathread.c sever/threadpool.c
```

建议顺手建一个只对 `mydb` 有权限的专用账号，再把上面 3 处的用户名也改掉：

```sql
CREATE USER 'cloud'@'localhost' IDENTIFIED BY '你的密码';
GRANT ALL PRIVILEGES ON mydb.* TO 'cloud'@'localhost';
FLUSH PRIVILEGES;
```

**6. 编译**

```bash
cd sever  && make -j"$(nproc)" && cd ..
cd client && make -j"$(nproc)" && cd ..
```

编译成功后会生成两个可执行文件：

```
sever/main      # 服务端
client/main     # 客户端
```

想重新编译或清理产物：

```bash
cd sever  && make clean && cd ..
cd client && make clean && cd ..
```

**7. 放通端口**

服务端至少占用 `主端口` 与 `主端口+1 ~ 主端口+N` 这一段，例如主端口 8888、4 个数据线程就占 8888~8892：

```bash
sudo ufw allow 8888:8892/tcp
```

如果部署在云主机上，还需要在控制台安全组里放通同样的端口段。

---

#### 使用说明

**1. 启动服务端**

```bash
cd sever
./main 0.0.0.0 8888 4
#      │       │    └─ 上传/下载数据线程数（占用 8889 ~ 8888+N 端口）
#      │       └────── 主端口
#      └────────────── 监听地址
```

启动成功能看到各数据线程的工作端口：

```
data thread 0 listening on port 8889
data thread 1 listening on port 8890
data thread 2 listening on port 8891
data thread 3 listening on port 8892
```

服务端启动时会自动 `mkdir test`，所有文件内容都落在 `sever/test/<sha1>`。

**2. 启动客户端**

另开一个终端：

```bash
cd client
./main 127.0.0.1 8888
#      │           └─ 服务端主端口
#      └───────────── 服务端 IP（代码用 inet_addr，只能填 IP，不能填域名）
```

**3. 注册与登录**

进入后先选 `1` 注册（输入用户名、密码），注册成功后选 `2` 登录。密码以服务端下发的 salt 加密后再传输，服务端与数据库都不保留明文。

**4. 客户端命令**

| 命令 | 示例 | 说明 |
| --- | --- | --- |
| `pwd` | `pwd` | 显示当前所在虚拟路径 |
| `ls` | `ls` / `ls dir1` / `ls /dir1` | 列目录，目录名后带 `/` 区分 |
| `cd` | `cd dir1` / `cd ..` / `cd /` / `cd a/../b` | 支持绝对路径、相对路径、`.`、`..`、多级路径 |
| `puts` | `puts local.txt` | 上传本地文件到当前目录，相同内容秒传 |
| `gets` | `gets remote.txt` | 下载到本地当前目录，带百分比进度 |
| `remove` | `remove dir1` | 删除文件或目录，目录递归软删除 |

**5. 一次完整的使用流程**

```bash
# 终端 A：启动服务端
cd sever && ./main 127.0.0.1 8888 4

# 终端 B：准备一个本地文件，再启动客户端
cd client
echo "hello cloud" > up.txt
./main 127.0.0.1 8888
#   选 1 注册 → 选 2 登录

pwd                     # 当前路径，初始是 /
ls                      # 根目录为空
puts up.txt             # 上传 up.txt
ls                      # 能看到 up.txt
rm -f up.txt            # 先删掉本地副本，方便观察下载
gets up.txt             # 从服务端下载回来
cat up.txt              # hello cloud
remove up.txt           # 删除远端文件
ls                      # 已消失
```

> 注意：`puts` / `gets` 的参数会被**原样当作文件名**，服务端不会按 `/` 拆分路径。所以不要写 `puts /tmp/a.txt`，正确做法是先 `cd` 到目标目录，再 `puts a.txt`。

**6. 停止服务端**

```bash
# 优雅退出：给父进程发 SIGUSR1，回收数据线程后有序退出
kill -USR1 "$(pgrep -f './main 0.0.0.0 8888' | head -1)"

# 或者直接强杀
pkill -f './main'
```

**7. 查看操作日志**

每次 cd / ls / pwd / puts / gets / remove 都会写入 syslog：

```bash
journalctl -t cloud_server -f
tail -f /var/log/syslog | grep cloud_server
```

**8. 关键机制说明**

*秒传（内容寻址存储）*：客户端上传前先算文件 SHA1；服务端检查 `test/<sha1>` 是否存在，存在就直接回 `SKIP` 只更新元数据，零字节传输；不存在才回 `READY` 收内容。落盘文件名就是 SHA1，相同内容天然只存一份。

*30 秒不活跃踢人*：维护 30 个格子的环形队列，`cursor` 每秒前进一格。用户每发一条命令就把它从旧格子摘掉、挂到当前格子尾部（计时重置）；游标推进到某一格时，格子里还挂着的用户就是“整整 30 秒没说话”的人，直接踢掉。结构体里内嵌链表节点，用 `container_of` 反推用户指针，删除是 O(1)，不需要额外扫描。

*主线程不被大文件拖死*：主连接只承载几百字节控制消息，文件字节全部走数据线程的独立端口。哪怕有人传 10 GB，主线程的 `accept`、短命令和踢人计时都照常。

**9. 常见问题**

| 现象 | 原因与处理 |
| --- | --- |
| 编译报 `mysql.h: No such file` | 缺开发头文件：`sudo apt install libmysqlclient-dev`（MariaDB 环境用 `libmariadb-dev`） |
| 链接报 `undefined reference to l8w8jwt_encode` | l8w8jwt 没装好：`ls /usr/local/lib/libl8w8jwt*` 确认后 `sudo ldconfig` |
| 运行报 `libl8w8jwt.so.2: cannot open` | 装到了 `/usr/local/lib` 但没进缓存：`sudo ldconfig`，或临时 `export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH` |
| 服务端起来就 `mysql connect failed` | ① MySQL 没起；② 密码还是代码里的旧值；③ 没建库建表 |
| 客户端连不上 | IP 必须填地址不能填域名；防火墙 / 安全组要放通 8888 和 8889~8888+N |
| 登录后 30 秒掉线 | 设计如此。改 `sever/idleTimer.h` 里的 `IDLE_SLOTS`（例如 300 就是 5 分钟）重新编译 |
| 上传下载卡住 | 看服务端是否回了 `READY`；若回 `TOKEN_ERROR` 多半是两端系统时间差太大（token 有 60 秒容错） |
| 大目录 `ls` 显示不全 | 响应受 `data[1000]` 限制，超大目录会被截断，属于已知限制 |

---

#### 参与贡献

1. Fork 本仓库
2. 新建 Feat_xxx 分支
3. 提交代码
4. 新建 Pull Request

提交前建议先本地跑一遍：

```bash
cd sever  && make clean && make -j"$(nproc)" && cd ..
cd client && make clean && make -j"$(nproc)" && cd ..
```

#### 特技

1. 使用 Readme\_XXX.md 来支持不同的语言，例如 Readme\_en.md, Readme\_zh.md（本仓库已有 `README.en.md`）
2. Gitee 官方博客 [blog.gitee.com](https://blog.gitee.com)
3. 你可以 [https://gitee.com/explore](https://gitee.com/explore) 这个地址来了解 Gitee 上的优秀开源项目
4. [GVP](https://gitee.com/gvp) 全称是 Gitee 最有价值开源项目，是综合评定出的优秀开源项目
5. Gitee 官方提供的使用手册 [https://gitee.com/help](https://gitee.com/help)
6. Gitee 封面人物是一档用来展示 Gitee 会员风采的栏目 [https://gitee.com/gitee-stars/](https://gitee.com/gitee-stars/)

#### 已知限制

- 数据库账号密码硬编码在 `main.c` / `datathread.c` / `threadpool.c`，尚未抽到配置文件。
- 传输全程明文 TCP，没有 TLS，公网部署需要自己套一层（stunnel / WireGuard）。
- `ls` 的响应受 `data[1000]` 限制，超大目录会截断。
- 文件内容只增不减，删除只是软删除，暂时没有 GC 回收 `test/` 下的孤儿文件。
- `puts` / `gets` 的参数被原样当作文件名，带 `/` 时会存成一个含斜杠的怪异名字，需要调用方自己保证只传文件名。
- 当前版本没有“新建目录”指令（第三期日志里提到过，但这条分支上未实现）。
- 暂无上传大小上限、断点续传、同一文件并发写的加锁。
- `taskQueue.c` / `threadpool.c` / `workFunction.c` 是第三期“长短命令分离 + 线程池”的遗留代码，主链路已改用数据线程模型，可以清理。
