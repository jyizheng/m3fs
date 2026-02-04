# 在 Mac 上部署 3FS 分布式文件系统

本文档记录了在 Mac (Apple Silicon M4 Pro) 上使用 UTM 虚拟机部署 3FS 分布式文件系统的完整过程。

## 目录

- [环境要求](#环境要求)
- [部署架构](#部署架构)
- [第一步：安装 UTM 虚拟机软件](#第一步安装-utm-虚拟机软件)
- [第二步：创建 Ubuntu 虚拟机](#第二步创建-ubuntu-虚拟机)
- [第三步：配置虚拟机](#第三步配置虚拟机)
- [第四步：克隆第二个节点](#第四步克隆第二个节点)
- [第五步：配置网络](#第五步配置网络)
- [第六步：安装 Docker](#第六步安装-docker)
- [第七步：下载 m3fs 部署工具](#第七步下载-m3fs-部署工具)
- [第八步：配置集群](#第八步配置集群)
- [第九步：部署 3FS](#第九步部署-3fs)
- [第十步：验证部署](#第十步验证部署)
- [常见问题](#常见问题)
- [附录：关键改动说明](#附录关键改动说明)

---

## 环境要求

### 硬件要求

| 组件 | 要求 |
|------|------|
| 主机 | Mac (Apple Silicon M1/M2/M3/M4) |
| 内存 | 至少 16GB（每个 VM 分配 4GB） |
| 磁盘 | 至少 100GB 可用空间 |
| 网络 | 可访问互联网（下载镜像） |

### 软件版本

| 软件 | 版本 | 下载地址 |
|------|------|----------|
| UTM | 4.4.5+ | https://mac.getutm.app/ |
| Ubuntu Server | 22.04.5 LTS (Jammy Jellyfish) ARM64 | https://ubuntu.com/download/server/arm |

### Docker 镜像

| 镜像 | 标签 | 架构 | 大小 |
|------|------|------|------|
| `open3fs/3fs` | `20250617-arm64-openeuler2203` | linux/arm64 | ~2.5GB |
| `bitnami/postgresql` | `latest` (17.2.0) | linux/arm64 | ~280MB |
| `foundationdb/foundationdb` | `7.3.63` | linux/arm64 | ~180MB |
| `clickhouse/clickhouse-server` | `latest` (25.x) | linux/arm64 | ~500MB |
| `grafana/grafana` | `latest` (11.x) | linux/arm64 | ~400MB |

> **注意**: `open3fs/3fs` 镜像必须使用 ARM64 专用标签 `20250617-arm64-openeuler2203`。默认的 `latest` 标签仅支持 x86_64，无法在 Apple Silicon 上运行。

## 部署架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Mac Host (M4 Pro)                        │
│                                                             │
│  ┌─────────────────────┐    ┌─────────────────────┐        │
│  │   Node1 (VM)        │    │   Node2 (VM)        │        │
│  │   192.168.64.2      │    │   192.168.64.3      │        │
│  │                     │    │                     │        │
│  │ - PostgreSQL        │    │ - Storage           │        │
│  │ - FoundationDB      │    │                     │        │
│  │ - ClickHouse        │    │                     │        │
│  │ - Grafana           │    │                     │        │
│  │ - Monitor           │    │                     │        │
│  │ - Mgmtd             │    │                     │        │
│  │ - Meta              │    │                     │        │
│  │ - Storage           │    │                     │        │
│  │ - Client (/mnt/3fs) │    │                     │        │
│  └─────────────────────┘    └─────────────────────┘        │
│              │                        │                     │
│              └────────────────────────┘                     │
│                    Shared Network                           │
│                   192.168.64.0/24                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 第一步：安装 UTM 虚拟机软件

1. 从 [UTM 官网](https://mac.getutm.app/) 下载 UTM
2. 或使用 Homebrew 安装：
   ```bash
   brew install --cask utm
   ```

## 第二步：创建 Ubuntu 虚拟机

### 2.1 下载 Ubuntu 镜像

下载 Ubuntu 22.04 LTS ARM64 Server 版本：

| 项目 | 值 |
|------|----|
| 版本 | Ubuntu 22.04.5 LTS (Jammy Jellyfish) |
| 架构 | ARM64 (AArch64) |
| 镜像类型 | Live Server |
| 文件名 | `ubuntu-22.04.5-live-server-arm64.iso` |
| 大小 | ~1.4GB |
| 下载地址 | https://ubuntu.com/download/server/arm |

**使用命令行下载：**

```bash
cd ~/Downloads
mkdir -p ubuntu && cd ubuntu
curl -L -o ubuntu-22.04-live-server-arm64.iso https://cdimage.ubuntu.com/releases/22.04/release/ubuntu-22.04.5-live-server-arm64.iso
```

> **重要**: 必须下载 **ARM64** 版本，不是 AMD64 (x86_64) 版本。Apple Silicon Mac 无法使用完整虚拟化运行 x86_64 虚拟机。

### 2.2 在 UTM 中创建虚拟机

1. 打开 UTM，点击 **"+"** 创建新虚拟机
2. 选择 **"Virtualize"**（使用 Apple 虚拟化框架，性能更好）
3. 选择 **"Linux"**
4. 选择下载的 Ubuntu ISO 文件
5. 配置硬件：
   - **内存**: 4096 MB (4GB)
   - **CPU**: 2-4 核
   - **存储**: 64 GB
6. 命名为 `node1` 或 `ubuntu-3fs`
7. 点击 **"Save"** 保存

### 2.3 安装 Ubuntu

1. 启动虚拟机
2. 按照安装向导完成安装：
   - 语言选择英文
   - 键盘布局选择默认
   - 网络使用 DHCP（自动获取）
   - 存储使用整个磁盘
   - 设置用户名和密码（本例使用 `andy` / `123456`）
   - 勾选安装 OpenSSH Server
3. 安装完成后重启

## 第三步：配置虚拟机

### 3.1 SSH 服务配置

如果 SSH 无法连接，可能需要重新生成主机密钥：

```bash
# 在虚拟机控制台中执行
sudo ssh-keygen -A
sudo systemctl restart sshd
```

### 3.2 配置 sudo 免密码

```bash
# 添加 NOPASSWD 配置
echo 'andy ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/andy
sudo chmod 440 /etc/sudoers.d/andy
```

### 3.3 同步系统时间

```bash
sudo timedatectl set-ntp true
```

### 3.4 加载 RDMA 内核模块

3FS 使用 RXE（软件 RDMA）模式，需要加载相关内核模块：

```bash
# 加载模块
sudo modprobe rdma_rxe

# 配置开机自动加载
echo "rdma_rxe" | sudo tee -a /etc/modules-load.d/rdma.conf

# 创建 RXE 设备（enp0s1 是网卡名，可能因系统而异）
sudo rdma link add enp0s1_rxe0 type rxe netdev enp0s1

# 验证
rdma link
```

## 第四步：克隆第二个节点

### 4.1 克隆虚拟机

1. 在 UTM 中关闭 node1
2. 右键点击 node1，选择 **"Clone"**
3. 命名为 `node2`

### 4.2 修改 node2 的 MAC 地址（重要！）

克隆的虚拟机 MAC 地址相同会导致网络冲突：

1. 在 UTM 中选择 node2，点击 **"Edit"**
2. 找到 **"Network"** 设置
3. 点击 MAC Address 旁边的 **"Random"** 按钮生成新 MAC 地址
4. 保存

## 第五步：配置网络

### 5.1 配置 node1 静态 IP（可选）

node1 通常使用 DHCP 获得的 192.168.64.2 即可。

### 5.2 配置 node2 静态 IP

在 node2 上执行：

```bash
# 禁用 cloud-init 网络配置
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

# 创建静态 IP 配置
sudo tee /etc/netplan/01-static-ip.yaml << 'EOF'
network:
  version: 2
  ethernets:
    enp0s1:
      addresses:
        - 192.168.64.3/24
      routes:
        - to: default
          via: 192.168.64.1
      nameservers:
        addresses:
          - 8.8.8.8
EOF

# 删除旧配置
sudo rm -f /etc/netplan/50-cloud-init.yaml

# 应用配置
sudo netplan apply
```

### 5.3 验证网络连通性

从 Mac 主机验证：

```bash
ping -c 2 192.168.64.2  # node1
ping -c 2 192.168.64.3  # node2
```

### 5.4 配置两个节点允许 root SSH 登录

在两个节点上执行：

```bash
# 设置 root 密码
echo -e "123456\n123456" | sudo passwd root

# 允许 root SSH 登录
sudo sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

## 第六步：安装 Docker

在两个节点上执行：

```bash
# 安装 Docker
curl -fsSL https://get.docker.com | sudo sh

# 将当前用户加入 docker 组
sudo usermod -aG docker $USER

# 启动 Docker
sudo systemctl enable docker
sudo systemctl start docker
```

## 第七步：下载 m3fs 部署工具

在 node1 上执行：

```bash
mkdir -p ~/m3fs && cd ~/m3fs

# 下载 m3fs 工具
curl -fsSL https://artifactory.open3fs.com/m3fs/getm3fs | bash

# 验证
./m3fs version
```

## 第八步：配置集群

在 node1 的 `~/m3fs/` 目录创建 `cluster.yml`：

```yaml
name: "open3fs"
workDir: "/opt/3fs"
networkType: "RXE"
logLevel: "INFO"

nodes:
  - name: node1
    host: "192.168.64.2"
    username: "root"
    password: "123456"
  - name: node2
    host: "192.168.64.3"
    username: "root"
    password: "123456"

services:
  client:
    nodes:
      - node1
    hostMountpoint: /mnt/3fs
  storage:
    nodes:
      - node1
      - node2
    diskType: "dir"
    replicationFactor: 2
  mgmtd:
    nodes:
      - node1
  meta:
    nodes:
      - node1
  fdb:
    nodes:
      - node1
  clickhouse:
    nodes:
      - node1
  postgresql:
    nodes:
      - node1
  monitor:
    nodes:
      - node1
  grafana:
    nodes:
      - node1

images:
  registry: ""
  3fs:
    repo: "open3fs/3fs"
    tag: "20250617-arm64-openeuler2203"
  postgresql:
    repo: "bitnami/postgresql"
    tag: "latest"
  fdb:
    repo: "foundationdb/foundationdb"
    tag: "7.3.63"
  clickhouse:
    repo: "clickhouse/clickhouse-server"
    tag: "latest"
  grafana:
    repo: "grafana/grafana"
    tag: "latest"
```

### 配置说明

| 配置项 | 说明 |
|--------|------|
| `networkType: "RXE"` | 使用软件 RDMA 模拟，适用于没有 RDMA 网卡的环境 |
| `diskType: "dir"` | 使用目录模拟存储，适用于测试环境 |
| `replicationFactor: 2` | 数据副本数，必须 >= 2（需要至少 2 个节点） |
| `username: "root"` | 必须使用 root，因为需要写入系统目录 |
| `images.3fs.tag` | ARM64 版本镜像标签 |

## 第九步：部署 3FS

在 node1 上执行：

```bash
cd ~/m3fs

# 第一步：准备网络环境（生成 ibdev2netdev 脚本等）
./m3fs cluster prepare -c cluster.yml

# 第二步：创建集群
./m3fs cluster create -c cluster.yml
```

### 预拉取镜像（可选，加快部署）

如果网络较慢，可以提前在两个节点上拉取镜像：

```bash
# 在两个节点上执行
sudo docker pull open3fs/3fs:20250617-arm64-openeuler2203
sudo docker pull bitnami/postgresql:latest
sudo docker pull foundationdb/foundationdb:7.3.63
sudo docker pull clickhouse/clickhouse-server:latest
sudo docker pull grafana/grafana:latest
```

## 第十步：验证部署

### 10.1 检查容器状态

```bash
sudo docker ps
```

应该看到以下容器运行中：
- `3fs-client`
- `3fs-storage`
- `3fs-meta`
- `3fs-mgmtd`
- `3fs-monitor`
- `3fs-grafana`
- `3fs-clickhouse`
- `3fs-fdb`
- `3fs-postgres`

### 10.2 检查挂载点

```bash
ls -la /mnt/3fs
```

### 10.3 测试读写

```bash
# 写入测试
echo "Hello 3FS!" | sudo tee /mnt/3fs/test.txt

# 读取测试
cat /mnt/3fs/test.txt
```

### 10.4 访问 Grafana 监控

- URL: http://192.168.64.2:3000
- 用户名: admin
- 密码: admin

---

## 使用 3FS

### 获取文件元数据

#### 方法一：使用标准 Linux 命令

```bash
# 基本文件信息
stat /mnt/3fs/test.txt
```

示例输出：
```
  File: /mnt/3fs/test.txt
  Size: 11              Blocks: 1          IO Block: 1048576 regular file
Device: 71h/113d        Inode: 112640      Links: 1
Access: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2026-02-04 19:55:50.000000000 +0000
Modify: 2026-02-04 19:55:50.000000000 +0000
Change: 2026-02-04 19:55:50.000000000 +0000
```

#### 方法二：使用 admin_cli（推荐，获取完整 3FS 元数据）

```bash
# 通过 mgmtd 容器执行 admin_cli
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml \
  'stat /test.txt'
```

示例输出：
```
Type           File
Inode          0x000000000001b800
NLink          1
Permission     0644
IFlags         0x00000000
Uid            0
Gid            0
Access         2026-02-04 19:55:50
Change         2026-02-04 19:55:50
Modified       2026-02-04 19:55:50
Length         11@0
DynamicStripe  0
```

#### 方法三：获取完整布局信息（包括数据分布）

```bash
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml \
  'stat /test.txt --display-layout --display-chunks'
```

输出包含：
- **Layout-ChainTable**: 链表 ID
- **Layout-ChunkSize**: 块大小（默认 1MB）
- **Layout-StripeSize**: 条带大小
- **Layout-Chains**: 数据分布在哪些 Chain 上

### 其他常用 admin_cli 命令

```bash
# 列出根目录文件
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'ls /'

# 列出集群节点
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'list-nodes'

# 列出存储链
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'list-chains'

# 列出存储目标
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'list-targets'

# 查看所有可用命令
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'help'
```

### 3FS 虚拟文件系统接口

3FS 在 `/mnt/3fs/3fs-virt/` 提供了一个虚拟文件系统接口，用于配置和诊断：

```bash
# 查看当前配置
ls -la /mnt/3fs/3fs-virt/get-conf/

# 示例：检查读缓存是否启用
cat /mnt/3fs/3fs-virt/get-conf/usr.enable_read_cache
```

---

## 常见问题

### Q1: SSH 连接被拒绝

```bash
# 重新生成 SSH 主机密钥
sudo ssh-keygen -A
sudo systemctl restart sshd
```

### Q2: 两个节点 IP 冲突

克隆的虚拟机可能有相同的 DHCP 客户端 ID，导致获得相同 IP。解决方法：
1. 修改 node2 的 MAC 地址（在 UTM 设置中）
2. 为 node2 配置静态 IP

### Q3: ibdev2netdev 是目录而不是文件

这是一个已知问题。`m3fs cluster prepare` 会正确生成该文件。确保在运行 `cluster create` 之前先运行 `cluster prepare`。

### Q4: 单节点部署失败 (ZeroDivisionError)

3FS 的数据放置算法要求至少 2 个存储节点。如果只有 1 个节点，会出现除零错误。解决方法：添加第二个节点。

### Q5: 权限被拒绝 (permission denied)

m3fs 需要写入系统目录（如 `/lib/systemd/system/`），必须在配置中使用 root 用户：

```yaml
nodes:
  - name: node1
    host: "192.168.64.2"
    username: "root"  # 必须是 root
    password: "123456"
```

### Q6: Docker 镜像拉取失败

ARM64 镜像标签可能不同：
- 3FS: `20250617-arm64-openeuler2203`（不是默认的 x86 标签）
- PostgreSQL: 使用 `bitnami/postgresql:latest`（不是 `open3fs/postgresql`）
- ClickHouse: 使用 `clickhouse/clickhouse-server:latest`

---

## 附录：关键改动说明

### 镜像标签修改

由于运行在 ARM64 架构上，需要使用兼容的镜像：

| 服务 | 原镜像 | 修改后 |
|------|--------|--------|
| 3FS | `open3fs/3fs:latest` | `open3fs/3fs:20250617-arm64-openeuler2203` |
| PostgreSQL | `open3fs/postgresql:latest` | `bitnami/postgresql:latest` |
| ClickHouse | `clickhouse/clickhouse-server:25.1.2.3` | `clickhouse/clickhouse-server:latest` |
| Grafana | `grafana/grafana:11.4.0` | `grafana/grafana:latest` |

### 网络配置

- 使用 RXE（软件 RDMA）模式，因为虚拟机没有物理 RDMA 网卡
- 需要加载 `rdma_rxe` 内核模块
- 使用 `rdma link add` 创建虚拟 RDMA 设备

### 存储配置

- 使用 `diskType: "dir"` 目录模式，适用于测试环境
- 生产环境应使用真实的 NVMe 磁盘

### 用户权限

- 配置文件中必须使用 `root` 用户
- m3fs 通过 SFTP 写入系统文件，普通用户权限不足

---

## 集群管理命令

```bash
# 查看集群状态
./m3fs cluster status -c cluster.yml

# 销毁集群
./m3fs cluster destroy -c cluster.yml

# 完全清理（包括网络配置）
./m3fs cluster destroy -c cluster.yml --all
```

---

## 参考链接

- [3FS 官方文档](https://github.com/open3fs/3fs)
- [m3fs 部署工具](https://github.com/open3fs/m3fs)
- [UTM 虚拟机](https://mac.getutm.app/)
- [Ubuntu Server ARM64](https://ubuntu.com/download/server/arm)
