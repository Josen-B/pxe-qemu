# AxVisor PXE 启动部署指南

## 概述

本文档详细描述如何在物理机环境中通过 PXE（Preboot Execution Environment）方式启动 AxVisor 内核。该方案适用于 x86_64 架构的真实硬件和虚拟化环境。

## 目录

- [系统要求](#系统要求)
- [工作原理](#工作原理)
- [快速开始](#快速开始)
- [详细配置](#详细配置)
- [故障排查](#故障排查)
- [高级配置](#高级配置)

## 系统要求

### 硬件要求

- **CPU**: x86_64 架构处理器，支持硬件虚拟化（Intel VT-x 或 AMD-V）
- **内存**: 至少 2GB RAM
- **网络**: 支持网络启动的网卡
- **存储**: 至少 10GB 可用磁盘空间

### 软件要求

- **操作系统**: Ubuntu 22.04/24.04 LTS 或其他基于 Debian 的发行版
- **必需软件**:
  - QEMU 7.0+ (qemu-system-x86_64)
  - dnsmasq 2.80+
  - iproute2
  - wget

### 权限要求

- 需要 root 权限执行部署脚本
- 需要 KVM 访问权限（用于硬件加速）

## 工作原理

### PXE 启动流程

```
┌─────────────────────────────────────────────────────────────┐
│                   QEMU / 物理机 (PXE Client)                │
│                                                             │
│  1. 网卡 PXE ROM 启动                                        │
│  2. 发送 DHCP Discover                                       │
│  3. 接收 DHCP Offer (IP + TFTP Server)                      │
│  4. 通过 TFTP 下载 undionly.kpxe                             │
│  5. 执行 iPXE，下载 boot.ipxe 脚本                           │
│  6. 根据 boot.ipxe 下载 kernel                               │
│  7. 启动 AxVisor 内核                                        │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ DHCP/TFTP 通信
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                     TAP 接口 (tap0)                          │
│                   虚拟二层网络设备                             │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│               dnsmasq (PXE Server)                          │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ DHCP Server  │  │ TFTP Server  │  │ 启动文件     │     │
│  │              │  │              │  │              │     │
│  │ - IP 分配    │  │ - 文件传输   │  │ - kpxe      │     │
│  │ - 选项配置   │  │              │  │ - boot.ipxe │     │
│  │              │  │              │  │ - kernel    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 网络拓扑

```
PXE Client (QEMU)      TAP Interface         PXE Server
    ┌─────────┐           ┌─────┐            ┌─────────┐
    │ eth0    ├───────────┤tap0 ├────────────┤ dnsmasq │
    │         │           │     │            │         │
    │动态获取IP│           │静态IP│            │ DHCP    │
    │.100-.150│           │.200  │            │ TFTP    │
    └─────────┘           └─────┘            └─────────┘
```

## 快速开始

### 1. 准备文件

确保以下文件存在：

```bash
/code/pxe/
├── axvisor          # AxVisor 内核文件
├── rootfs.img       # rootfs 磁盘镜像
└── pxe-deploy.sh    # 自动化部署脚本
```

### 2. 一键部署

```bash
# 赋予执行权限
chmod +x pxe-deploy.sh

# 完整安装（包括软件包、网络配置、服务启动）
sudo ./pxe-deploy.sh --install

# 测试 PXE 启动
sudo ./pxe-deploy.sh --test
```

### 3. 验证结果

成功启动后，您将看到：

```
iPXE (PCI 00:02.0) starting execution...ok
net0: 192.168.1.111/255.255.255.0 gw 192.168.1.1
tftp://192.168.1.200/kernel... ok

       d8888                            .d88888b.   .d8888b.
      d88888                           d88P" "Y88b d88P  Y88b
     d88P888                           888     888 Y88b.
    d88P 888 888d888  .d8888b  .d88b.  888     888  "Y888b.
   ...

[  0.383303 0:2 axvisor:45] Starting virtualization...
[  0.409650 0:2 axvisor::vmm:87] a VM exited, current running VM count: 1

NN   NN  iii               bb        OOOOO    SSSSS
NNN  NN       mm mm mmmm   bb       OO   OO  SS
...
```

## 详细配置

### 自动化脚本使用

#### 基本命令

```bash
# 显示帮助信息
./pxe-deploy.sh --help

# 完整安装
./pxe-deploy.sh --install

# 仅启动服务（假设已配置）
./pxe-deploy.sh --start

# 测试 PXE 启动
./pxe-deploy.sh --test

# 清理环境
./pxe-deploy.sh --clean

# 查看状态
./pxe-deploy.sh --status
```

#### 高级选项

```bash
# 指定自定义内核文件
./pxe-deploy.sh --install --kernel /path/to/custom/kernel

# 指定自定义 rootfs
./pxe-deploy.sh --test --rootfs /path/to/custom/rootfs.img

# 指定自定义网段
./pxe-deploy.sh --install --network 192.168.100.0/24

# 指定自定义 TAP IP
./pxe-deploy.sh --install --tap-ip 192.168.1.100
```

### 手动配置步骤

如果需要手动配置，请按以下步骤操作：

#### 步骤 1: 安装软件包

```bash
sudo apt-get update
sudo apt-get install -y dnsmasq qemu-system-x86 iproute2 wget
```

#### 步骤 2: 创建 TAP 接口

```bash
# 创建 tap0 接口
sudo ip tuntap add dev tap0 mode tap multi_queue
sudo ip link set tap0 up
sudo ip addr add 192.168.1.200/24 dev tap0
```

#### 步骤 3: 配置 dnsmasq

创建配置文件 `/etc/dnsmasq.d/pxe.conf`:

```conf
# 关闭本地 DNS 功能
port=0

# 监听接口
interface=tap0
bind-interfaces

# DHCP 配置
dhcp-range=192.168.1.100,192.168.1.150,12h
dhcp-option=3,192.168.1.1            # 默认网关
dhcp-option=6,8.8.8.8                # DNS 服务器

# PXE 启动配置
dhcp-boot=undionly.kpxe
pxe-service=x86PC, "iPXE", boot.ipxe

# TFTP 配置
enable-tftp
tftp-root=/var/lib/tftpboot
```

#### 步骤 4: 准备启动文件

```bash
# 创建 TFTP 目录
sudo mkdir -p /var/lib/tftpboot
sudo chmod -R 777 /var/lib/tftpboot

# 下载 iPXE
sudo wget -O /var/lib/tftpboot/undionly.kpxe https://boot.ipxe.org/undionly.kpxe

# 复制内核
sudo cp axvisor /var/lib/tftpboot/kernel

# 创建 iPXE 启动脚本
cat << 'EOF' | sudo tee /var/lib/tftpboot/boot.ipxe
#!ipxe
kernel tftp://192.168.1.200/kernel console=ttyS0,115200n8
boot
EOF
```

#### 步骤 5: 启动服务

```bash
# 停止可能冲突的服务
sudo systemctl stop tftpd-hpa
sudo systemctl disable tftpd-hpa

# 启动 dnsmasq
sudo systemctl start dnsmasq
sudo systemctl enable dnsmasq
```

#### 步骤 6: 测试启动

```bash
sudo qemu-system-x86_64 \
  -boot n \
  -m 128M \
  -smp 1 \
  -machine q35 \
  -cpu host \
  -enable-kvm \
  -netdev tap,id=mynet0,ifname=tap0,script=no,downscript=no,vhost=off,queues=2 \
  -device virtio-net-pci,netdev=mynet0,mac=52:54:00:12:34:56 \
  -device virtio-blk-pci,drive=disk0 \
  -drive id=disk0,if=none,format=raw,file=rootfs.img \
  -nographic
```

### QEMU 参数说明

| 参数 | 说明 |
|------|------|
| `-boot n` | 从网络启动 |
| `-m 128M` | 分配 128MB 内存 |
| `-smp 1` | 使用 1 个 CPU 核心 |
| `-machine q35` | 使用 Q35 芯片组 |
| `-cpu host` | 使用宿主机 CPU 特性 |
| `-enable-kvm` | 启用 KVM 硬件加速 |
| `-netdev tap` | 使用 TAP 网络设备 |
| `-device virtio-net-pci` | 使用 virtio 网络驱动 |
| `-device virtio-blk-pci` | 使用 virtio 块设备驱动 |
| `-nographic` | 无图形界面，使用串口控制台 |

## 故障排查

### 常见问题

#### 1. DHCP 服务无法启动

**症状**:
```
Job for dnsmasq.service failed
failed to create listening socket for 192.168.1.200: Address already in use
```

**解决方案**:
```bash
# 检查端口占用
sudo netstat -tuln | grep -E ':(67|69)\s'

# 停止冲突的 TFTP 服务
sudo systemctl stop tftpd-hpa
sudo killall in.tftpd

# 重启 dnsmasq
sudo systemctl restart dnsmasq
```

#### 2. TFTP 文件传输失败

**症状**:
```
TFTP open timeout
File not found
```

**解决方案**:
```bash
# 检查文件权限
ls -la /var/lib/tftpboot/

# 修复权限
sudo chmod -R 755 /var/lib/tftpboot/

# 检查文件是否存在
ls -la /var/lib/tftpboot/{undionly.kpxe,boot.ipxe,kernel}
```

#### 3. 内核启动失败

**症状**:
```
kernel panic
无法加载内核
```

**解决方案**:
```bash
# 检查内核文件完整性
file /var/lib/tftpboot/kernel
md5sum axvisor /var/lib/tftpboot/kernel

# 确认 boot.ipxe 配置正确
cat /var/lib/tftpboot/boot.ipxe

# 确认 TAP IP 地址正确
ip addr show tap0
```

#### 4. QEMU 无法访问磁盘镜像

**症状**:
```
Failed to get "write" lock
Is another process using the image [rootfs.img]?
```

**解决方案**:
```bash
# 查找占用进程
lsof rootfs.img

# 终止进程
sudo kill -9 <PID>

# 或者使用只读模式
-drive id=disk0,if=none,format=raw,file=rootfs.img,readonly=on
```

#### 5. KVM 加速不可用

**症状**:
```
Could not access KVM kernel module: No such file or directory
```

**解决方案**:
```bash
# 检查 CPU 虚拟化支持
egrep -c '(vmx|svm)' /proc/cpuinfo

# 加载 KVM 模块
sudo modprobe kvm_intel  # Intel CPU
sudo modprobe kvm_amd    # AMD CPU

# 检查权限
ls -la /dev/kvm
sudo chmod 666 /dev/kvm
```

### 调试技巧

#### 查看 DHCP 日志

```bash
# 实时查看 dnsmasq 日志
sudo journalctl -u dnsmasq -f

# 查看最近的 DHCP 交互
sudo journalctl -u dnsmasq -n 100 | grep -E "(DHCP|TFTP)"
```

#### 测试 TFTP 服务

```bash
# 安装 TFTP 客户端
sudo apt-get install tftp

# 测试文件下载
tftp 192.168.1.200
tftp> get boot.ipxe
tftp> quit

# 检查下载的文件
ls -la boot.ipxe
```

#### 网络连通性测试

```bash
# 检查 tap0 接口
ip link show tap0
ip addr show tap0

# 从 QEMU 内部测试（如果已启动）
# 在 nimbos shell 中:
ping 192.168.1.200
```

## 高级配置

### 多网段支持

如果需要支持多个网段，修改 dnsmasq 配置：

```conf
# /etc/dnsmasq.d/pxe.conf
interface=tap0
bind-interfaces

# 主网段
dhcp-range=192.168.1.100,192.168.1.150,12h

# 额外网段（需要多个 tap 接口）
# interface=tap1
# dhcp-range=192.168.2.100,192.168.2.150,12h
```

### 安全性配置

#### 防火墙规则

```bash
# 开放 DHCP 和 TFTP 端口
sudo ufw allow 67/udp comment 'DHCP'
sudo ufw allow 69/udp comment 'TFTP'

# 限制访问来源（可选）
sudo ufw allow from 192.168.1.0/24 to any port 67 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 69 proto udp
```

#### TFTP 安全选项

```conf
# /etc/dnsmasq.d/pxe.conf
# 限制 TFTP 访问
tftp-no-fail
tftp-secure  # 只允许 tftp 用户访问
```

### 性能优化

#### QEMU 优化

```bash
# 使用更多 CPU 核心
-smp 2

# 增加内存
-m 512M

# 启用大页内存
-mem-path /dev/hugepages

# 使用 io_uring
-device virtio-blk-pci,drive=disk0,iothread=io0
-object iothread,id=io0
```

#### 网络优化

```bash
# 启用 vhost 加速
-netdev tap,id=mynet0,ifname=tap0,script=no,downscript=no,vhost=on

# 使用多队列
-device virtio-net-pci,netdev=mynet0,mq=on,vectors=6
```

### 持久化配置

#### 开机自启动

```bash
# 创建 systemd 服务
cat << 'EOF' | sudo tee /etc/systemd/system/pxe-tap.service
[Unit]
Description=Setup PXE TAP Interface
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/ip tuntap add dev tap0 mode tap multi_queue
ExecStart=/usr/sbin/ip link set tap0 up
ExecStart=/usr/sbin/ip addr add 192.168.1.200/24 dev tap0
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

# 启用服务
sudo systemctl daemon-reload
sudo systemctl enable pxe-tap.service
sudo systemctl start pxe-tap.service
```

### 监控和日志

#### 启用详细日志

```conf
# /etc/dnsmasq.d/pxe.conf
log-dhcp
log-queries
log-facility=/var/log/dnsmasq-pxe.log
```

#### 日志轮转

```bash
# /etc/logrotate.d/dnsmasq-pxe
/var/log/dnsmasq-pxe.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    create 0640 dnsmasq dnsmasq
}
```

## 真实硬件部署

### 物理机启动步骤

1. **连接网络**: 将物理机连接到运行 PXE 服务的网络
2. **配置 BIOS**:
   - 进入 BIOS 设置（通常按 F2、F12 或 Del 键）
   - 启用网络启动（Network Boot / PXE Boot）
   - 设置启动顺序为 Network First
3. **启动过程**:
   - 重启物理机
   - 等待 PXE 引导
   - 观察启动日志

### 注意事项

- 确保 BIOS 支持且已启用 PXE 功能
- 不同厂商的 BIOS 界面可能不同
- 某些网卡可能需要特定的 PXE ROM 版本
- 建议使用千兆以太网以获得更快的启动速度

## 参考资源

- [iPXE 官方文档](http://ipxe.org/docs)
- [dnsmasq 手册](http://www.thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)
- [QEMU 文档](https://www.qemu.org/docs/master/)
- [PXE 规范](https://www.intel.com/content/www/us/en/architecture-and-technology/universal-network-boot-agent.html)

## 附录

### 文件清单

```
/var/lib/tftpboot/
├── undionly.kpxe     # iPXE 引导程序 (70KB)
├── boot.ipxe         # iPXE 启动脚本 (配置文件)
└── kernel            # AxVisor 内核 (约2.4MB)

/etc/dnsmasq.d/
└── pxe.conf          # dnsmasq PXE 配置

/etc/systemd/system/
└── pxe-tap.service   # TAP 接口 systemd 服务 (可选)
```

### 端口说明

| 端口 | 协议 | 用途 |
|------|------|------|
| 67/udp | DHCP | DHCP 服务器端口 |
| 68/udp | DHCP | DHCP 客户端端口 |
| 69/udp | TFTP | TFTP 服务器端口 |

### 环境变量

脚本支持以下环境变量：

```bash
# 自定义网段
export PXE_NETWORK="192.168.100.0/24"

# 自定义 TAP IP
export PXE_TAP_IP="192.168.100.200"

# 自定义内核路径
export PXE_KERNEL="/path/to/kernel"

# 自定义 rootfs 路径
export PXE_ROOTFS="/path/to/rootfs.img"
```

---

**文档版本**: 1.0  
**最后更新**: 2026-03-13  
**作者**: AxVisor Team  
**许可**: MIT License
