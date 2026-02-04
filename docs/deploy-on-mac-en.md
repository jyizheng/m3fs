# Deploying 3FS Distributed File System on Mac

This document records the complete process of deploying the 3FS distributed file system on Mac (Apple Silicon M4 Pro) using UTM virtual machines.

## Table of Contents

- [Requirements](#requirements)
- [Deployment Architecture](#deployment-architecture)
- [Step 1: Install UTM Virtualization Software](#step-1-install-utm-virtualization-software)
- [Step 2: Create Ubuntu Virtual Machine](#step-2-create-ubuntu-virtual-machine)
- [Step 3: Configure Virtual Machine](#step-3-configure-virtual-machine)
- [Step 4: Clone Second Node](#step-4-clone-second-node)
- [Step 5: Configure Network](#step-5-configure-network)
- [Step 6: Install Docker](#step-6-install-docker)
- [Step 7: Download m3fs Deployment Tool](#step-7-download-m3fs-deployment-tool)
- [Step 8: Configure Cluster](#step-8-configure-cluster)
- [Step 9: Deploy 3FS](#step-9-deploy-3fs)
- [Step 10: Verify Deployment](#step-10-verify-deployment)
- [Troubleshooting](#troubleshooting)
- [Appendix: Key Modifications](#appendix-key-modifications)

---

## Requirements

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| Host | Mac (Apple Silicon M1/M2/M3/M4) |
| Memory | At least 16GB (4GB per VM) |
| Disk | At least 100GB free space |
| Network | Internet access (for downloading images) |

### Software Versions

| Software | Version | Download URL |
|----------|---------|-------------|
| UTM | 4.4.5+ | https://mac.getutm.app/ |
| Ubuntu Server | 22.04.5 LTS (Jammy Jellyfish) ARM64 | https://ubuntu.com/download/server/arm |

### Docker Images

| Image | Tag | Architecture | Size |
|-------|-----|--------------|------|
| `open3fs/3fs` | `20250617-arm64-openeuler2203` | linux/arm64 | ~2.5GB |
| `bitnami/postgresql` | `latest` (17.2.0) | linux/arm64 | ~280MB |
| `foundationdb/foundationdb` | `7.3.63` | linux/arm64 | ~180MB |
| `clickhouse/clickhouse-server` | `latest` (25.x) | linux/arm64 | ~500MB |
| `grafana/grafana` | `latest` (11.x) | linux/arm64 | ~400MB |

> **Note**: The `open3fs/3fs` image must use the ARM64 specific tag `20250617-arm64-openeuler2203`. The default `latest` tag is for x86_64 only and will not work on Apple Silicon.

## Deployment Architecture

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

## Step 1: Install UTM Virtualization Software

1. Download UTM from the [official website](https://mac.getutm.app/)
2. Or install using Homebrew:
   ```bash
   brew install --cask utm
   ```

## Step 2: Create Ubuntu Virtual Machine

### 2.1 Download Ubuntu Image

Download Ubuntu 22.04 LTS ARM64 Server version:

| Item | Value |
|------|-------|
| Version | Ubuntu 22.04.5 LTS (Jammy Jellyfish) |
| Architecture | ARM64 (AArch64) |
| Image Type | Live Server |
| Filename | `ubuntu-22.04.5-live-server-arm64.iso` |
| Size | ~1.4GB |
| Download URL | https://ubuntu.com/download/server/arm |

**Download via command line:**

```bash
cd ~/Downloads
mkdir -p ubuntu && cd ubuntu
curl -L -o ubuntu-22.04-live-server-arm64.iso https://cdimage.ubuntu.com/releases/22.04/release/ubuntu-22.04.5-live-server-arm64.iso
```

> **Important**: You must download the **ARM64** version, not the AMD64 (x86_64) version. Apple Silicon Macs cannot run x86_64 VMs with full virtualization.

### 2.2 Create Virtual Machine in UTM

1. Open UTM, click **"+"** to create a new virtual machine
2. Select **"Virtualize"** (uses Apple Virtualization framework for better performance)
3. Select **"Linux"**
4. Choose the downloaded Ubuntu ISO file
5. Configure hardware:
   - **Memory**: 4096 MB (4GB)
   - **CPU**: 2-4 cores
   - **Storage**: 64 GB
6. Name it `node1` or `ubuntu-3fs`
7. Click **"Save"**

### 2.3 Install Ubuntu

1. Start the virtual machine
2. Follow the installation wizard:
   - Select English language
   - Use default keyboard layout
   - Use DHCP for network (automatic)
   - Use entire disk for storage
   - Set username and password (this guide uses `andy` / `123456`)
   - Check "Install OpenSSH Server"
3. Reboot after installation completes

## Step 3: Configure Virtual Machine

### 3.1 SSH Service Configuration

If SSH connection is refused, regenerate host keys:

```bash
# Execute in VM console
sudo ssh-keygen -A
sudo systemctl restart sshd
```

### 3.2 Configure Passwordless Sudo

```bash
# Add NOPASSWD configuration
echo 'andy ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/andy
sudo chmod 440 /etc/sudoers.d/andy
```

### 3.3 Sync System Time

```bash
sudo timedatectl set-ntp true
```

### 3.4 Load RDMA Kernel Modules

3FS uses RXE (software RDMA) mode, requiring related kernel modules:

```bash
# Load modules
sudo modprobe rdma_rxe

# Configure auto-load on boot
echo "rdma_rxe" | sudo tee -a /etc/modules-load.d/rdma.conf

# Create RXE device (enp0s1 is the NIC name, may vary)
sudo rdma link add enp0s1_rxe0 type rxe netdev enp0s1

# Verify
rdma link
```

## Step 4: Clone Second Node

### 4.1 Clone Virtual Machine

1. Shut down node1 in UTM
2. Right-click node1, select **"Clone"**
3. Name it `node2`

### 4.2 Change node2's MAC Address (Important!)

Cloned VMs have identical MAC addresses, causing network conflicts:

1. Select node2 in UTM, click **"Edit"**
2. Find **"Network"** settings
3. Click the **"Random"** button next to MAC Address to generate a new one
4. Save

## Step 5: Configure Network

### 5.1 Configure node1 Static IP (Optional)

Node1 can usually use the DHCP-assigned 192.168.64.2.

### 5.2 Configure node2 Static IP

Execute on node2:

```bash
# Disable cloud-init network configuration
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

# Create static IP configuration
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

# Remove old configuration
sudo rm -f /etc/netplan/50-cloud-init.yaml

# Apply configuration
sudo netplan apply
```

### 5.3 Verify Network Connectivity

Verify from Mac host:

```bash
ping -c 2 192.168.64.2  # node1
ping -c 2 192.168.64.3  # node2
```

### 5.4 Enable Root SSH Login on Both Nodes

Execute on both nodes:

```bash
# Set root password
echo -e "123456\n123456" | sudo passwd root

# Allow root SSH login
sudo sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

## Step 6: Install Docker

Execute on both nodes:

```bash
# Install Docker
curl -fsSL https://get.docker.com | sudo sh

# Add current user to docker group
sudo usermod -aG docker $USER

# Start Docker
sudo systemctl enable docker
sudo systemctl start docker
```

## Step 7: Download m3fs Deployment Tool

Execute on node1:

```bash
mkdir -p ~/m3fs && cd ~/m3fs

# Download m3fs tool
curl -fsSL https://artifactory.open3fs.com/m3fs/getm3fs | bash

# Verify
./m3fs version
```

## Step 8: Configure Cluster

Create `cluster.yml` in node1's `~/m3fs/` directory:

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

### Configuration Notes

| Setting | Description |
|---------|-------------|
| `networkType: "RXE"` | Software RDMA emulation, suitable for environments without RDMA NICs |
| `diskType: "dir"` | Directory-based storage emulation, suitable for testing |
| `replicationFactor: 2` | Data replication factor, must be >= 2 (requires at least 2 nodes) |
| `username: "root"` | Must use root, as system directories need to be written |
| `images.3fs.tag` | ARM64 version image tag |

## Step 9: Deploy 3FS

Execute on node1:

```bash
cd ~/m3fs

# Step 1: Prepare network environment (generates ibdev2netdev script, etc.)
./m3fs cluster prepare -c cluster.yml

# Step 2: Create cluster
./m3fs cluster create -c cluster.yml
```

### Pre-pull Images (Optional, speeds up deployment)

If network is slow, pre-pull images on both nodes:

```bash
# Execute on both nodes
sudo docker pull open3fs/3fs:20250617-arm64-openeuler2203
sudo docker pull bitnami/postgresql:latest
sudo docker pull foundationdb/foundationdb:7.3.63
sudo docker pull clickhouse/clickhouse-server:latest
sudo docker pull grafana/grafana:latest
```

## Step 10: Verify Deployment

### 10.1 Check Container Status

```bash
sudo docker ps
```

You should see these containers running:
- `3fs-client`
- `3fs-storage`
- `3fs-meta`
- `3fs-mgmtd`
- `3fs-monitor`
- `3fs-grafana`
- `3fs-clickhouse`
- `3fs-fdb`
- `3fs-postgres`

### 10.2 Check Mount Point

```bash
ls -la /mnt/3fs
```

### 10.3 Test Read/Write

```bash
# Write test
echo "Hello 3FS!" | sudo tee /mnt/3fs/test.txt

# Read test
cat /mnt/3fs/test.txt
```

### 10.4 Access Grafana Monitoring

- URL: http://192.168.64.2:3000
- Username: admin
- Password: admin

---

## Working with 3FS

### Getting File Metadata

#### Method 1: Using Standard Linux Commands

```bash
# Basic file information
stat /mnt/3fs/test.txt
```

Example output:
```
  File: /mnt/3fs/test.txt
  Size: 11              Blocks: 1          IO Block: 1048576 regular file
Device: 71h/113d        Inode: 112640      Links: 1
Access: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2026-02-04 19:55:50.000000000 +0000
Modify: 2026-02-04 19:55:50.000000000 +0000
Change: 2026-02-04 19:55:50.000000000 +0000
```

#### Method 2: Using admin_cli (Recommended for Full 3FS Metadata)

```bash
# Get file metadata via mgmtd container
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml \
  'stat /test.txt'
```

Example output:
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

#### Method 3: Get Full Layout Information (Including Data Distribution)

```bash
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml \
  'stat /test.txt --display-layout --display-chunks'
```

Output includes:
- **Layout-ChainTable**: Chain table ID
- **Layout-ChunkSize**: Chunk size (default 1MB)
- **Layout-StripeSize**: Stripe size
- **Layout-Chains**: Which chains the data is distributed on

### Other Useful admin_cli Commands

```bash
# List files in root directory
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'ls /'

# List cluster nodes
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'list-nodes'

# List storage chains
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'list-chains'

# List storage targets
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'list-targets'

# Show all available commands
sudo docker exec 3fs-mgmtd /opt/3fs/bin/admin_cli \
  -cfg /opt/3fs/etc/admin_cli.toml 'help'
```

### 3FS Virtual Filesystem Interface

3FS provides a virtual filesystem interface at `/mnt/3fs/3fs-virt/` for configuration and diagnostics:

```bash
# View current configuration
ls -la /mnt/3fs/3fs-virt/get-conf/

# Example: Check if read cache is enabled
cat /mnt/3fs/3fs-virt/get-conf/usr.enable_read_cache
```

---

## Troubleshooting

### Q1: SSH Connection Refused

```bash
# Regenerate SSH host keys
sudo ssh-keygen -A
sudo systemctl restart sshd
```

### Q2: Both Nodes Have Same IP Address

Cloned VMs may have the same DHCP client ID, resulting in identical IPs. Solutions:
1. Change node2's MAC address (in UTM settings)
2. Configure static IP for node2

### Q3: ibdev2netdev is a Directory Instead of a File

This is a known issue. `m3fs cluster prepare` will correctly generate this file. Make sure to run `cluster prepare` before `cluster create`.

### Q4: Single Node Deployment Fails (ZeroDivisionError)

3FS's data placement algorithm requires at least 2 storage nodes. With only 1 node, a division by zero error occurs. Solution: Add a second node.

### Q5: Permission Denied

m3fs needs to write to system directories (e.g., `/lib/systemd/system/`), so root user must be used in the configuration:

```yaml
nodes:
  - name: node1
    host: "192.168.64.2"
    username: "root"  # Must be root
    password: "123456"
```

### Q6: Docker Image Pull Failure

ARM64 image tags may differ:
- 3FS: `20250617-arm64-openeuler2203` (not the default x86 tag)
- PostgreSQL: Use `bitnami/postgresql:latest` (not `open3fs/postgresql`)
- ClickHouse: Use `clickhouse/clickhouse-server:latest`

---

## Appendix: Key Modifications

### Image Tag Changes

Due to running on ARM64 architecture, compatible images are required:

| Service | Original Image | Modified |
|---------|----------------|----------|
| 3FS | `open3fs/3fs:latest` | `open3fs/3fs:20250617-arm64-openeuler2203` |
| PostgreSQL | `open3fs/postgresql:latest` | `bitnami/postgresql:latest` |
| ClickHouse | `clickhouse/clickhouse-server:25.1.2.3` | `clickhouse/clickhouse-server:latest` |
| Grafana | `grafana/grafana:11.4.0` | `grafana/grafana:latest` |

### Network Configuration

- Uses RXE (software RDMA) mode since VMs don't have physical RDMA NICs
- Requires loading `rdma_rxe` kernel module
- Uses `rdma link add` to create virtual RDMA device

### Storage Configuration

- Uses `diskType: "dir"` directory mode, suitable for testing
- Production environments should use real NVMe disks

### User Permissions

- Configuration file must use `root` user
- m3fs writes system files via SFTP, regular users lack permissions

---

## Cluster Management Commands

```bash
# Check cluster status
./m3fs cluster status -c cluster.yml

# Destroy cluster
./m3fs cluster destroy -c cluster.yml

# Complete cleanup (including network configuration)
./m3fs cluster destroy -c cluster.yml --all
```

---

## References

- [3FS Official Documentation](https://github.com/open3fs/3fs)
- [m3fs Deployment Tool](https://github.com/open3fs/m3fs)
- [UTM Virtual Machine](https://mac.getutm.app/)
- [Ubuntu Server ARM64](https://ubuntu.com/download/server/arm)
