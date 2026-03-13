# PXE 部署脚本使用示例

本文档提供 `pxe-deploy.sh` 脚本在不同场景下的使用示例。

## 场景 1: 首次部署

### 完整安装

```bash
# 1. 下载或准备内核和rootfs文件
# 确保当前目录有 axvisor 和 rootfs.img 文件

# 2. 赋予脚本执行权限
chmod +x pxe-deploy.sh

# 3. 执行完整安装（需要root权限）
sudo ./pxe-deploy.sh --install
```

安装过程将：
1. 检测系统环境
2. 安装必要的软件包（dnsmasq, qemu 等）
3. 创建 tap0 网络接口
4. 配置 dnsmasq 服务（DHCP + TFTP）
5. 准备 TFTP 启动文件
6. 启动 PXE 服务

### 验证安装

```bash
# 查看环境状态
sudo ./pxe-deploy.sh --status

# 测试 PXE 启动
sudo ./pxe-deploy.sh --test
```

## 场景 2: 自定义网段

如果默认网段 (192.168.1.0/24) 与现有网络冲突：

```bash
# 使用 192.168.100.0/24 网段
sudo ./pxe-deploy.sh --install --network 192.168.100.0/24

# 或使用 10.0.0.0/24 网段
sudo ./pxe-deploy.sh --install --network 10.0.0.0/24 --tap-ip 10.0.0.200
```

## 场景 3: 使用不同的内核版本

```bash
# 指定自定义内核文件
sudo ./pxe-deploy.sh --install --kernel /path/to/custom/axvisor-v2

# 测试不同的 rootfs
sudo ./pxe-deploy.sh --test --rootfs /path/to/custom/rootfs-v2.img
```

## 场景 4: 重复测试

```bash
# 第一次测试
sudo ./pxe-deploy.sh --test

# 修改配置或内核后，重新测试
# 不需要重新安装，只需重启服务
sudo ./pxe-deploy.sh --start
sudo ./pxe-deploy.sh --test

# 或者直接再次测试（脚本会自动检测并重启服务）
sudo ./pxe-deploy.sh --test
```

## 场景 5: 环境清理

```bash
# 清理 PXE 环境（会提示是否删除TFTP文件）
sudo ./pxe-deploy.sh --clean

# 完全重新部署
sudo ./pxe-deploy.sh --clean
sudo ./pxe-deploy.sh --install
```

## 场景 6: 在不同物理机上部署

### 服务器 A (192.168.1.0/24 网段)

```bash
# 在服务器 A 上
sudo ./pxe-deploy.sh --install --network 192.168.1.0/24 --tap-ip 192.168.1.200
```

### 服务器 B (10.10.0.0/24 网段)

```bash
# 在服务器 B 上
sudo ./pxe-deploy.sh --install --network 10.10.0.0/24 --tap-ip 10.10.0.100
```

## 场景 7: 集成到 CI/CD 流程

```bash
#!/bin/bash
# ci-test.sh - 自动化测试脚本

set -e

echo "=== 开始 PXE 启动测试 ==="

# 清理旧环境
sudo ./pxe-deploy.sh --clean

# 部署新环境
sudo ./pxe-deploy.sh --install --kernel ./build/axvisor-latest

# 测试启动（超时30秒）
timeout 30 sudo ./pxe-deploy.sh --test || {
    echo "启动超时或失败"
    exit 1
}

echo "=== 测试成功 ==="
```

## 场景 8: 调试模式

```bash
# 启用详细日志
sudo ./pxe-deploy.sh --install

# 查看详细日志
sudo journalctl -u dnsmasq -f

# 在另一个终端测试
sudo ./pxe-deploy.sh --test

# 手动检查网络
ip addr show tap0
sudo netstat -tuln | grep -E ':(67|69)\s'

# 手动测试 TFTP
tftp 192.168.1.200
tftp> get boot.ipxe
tftp> quit
```

## 场景 9: 远程服务器部署

```bash
# 在本地机器上
# 1. 将脚本和文件复制到远程服务器
scp -r pxe-deploy.sh axvisor rootfs.img user@remote-server:/tmp/pxe/

# 2. SSH 到远程服务器
ssh user@remote-server

# 3. 在远程服务器上执行
cd /tmp/pxe
chmod +x pxe-deploy.sh
sudo ./pxe-deploy.sh --install
sudo ./pxe-deploy.sh --test
```

## 场景 10: 多网卡环境

如果服务器有多个网卡：

```bash
# 1. 检查可用网卡
ip link show

# 2. 手动创建特定网段的 tap 接口
sudo ip tuntap add dev tap0 mode tap multi_queue
sudo ip link set tap0 up
sudo ip addr add 192.168.100.200/24 dev tap0

# 3. 修改 dnsmasq 配置（指定接口）
# 编辑 /etc/dnsmasq.d/pxe.conf
# 确认 interface=tap0

# 4. 启动服务
sudo systemctl restart dnsmasq

# 5. 测试
sudo ./pxe-deploy.sh --test
```

## 场景 11: 嵌套虚拟化

在虚拟机内部运行 QEMU：

```bash
# 确保外层虚拟机启用了嵌套虚拟化
# Intel: cat /sys/module/kvm_intel/parameters/nested
# AMD: cat /sys/module/kvm_amd/parameters/nested

# 如果未启用，加载模块
sudo modprobe kvm_intel nested=1

# 然后正常部署
sudo ./pxe-deploy.sh --install
sudo ./pxe-deploy.sh --test
```

## 场景 12: 使用环境变量

```bash
# 设置环境变量
export PXE_NETWORK="192.168.50.0/24"
export PXE_TAP_IP="192.168.50.200"
export PXE_KERNEL="./build/axvisor-debug"
export PXE_ROOTFS="./images/test-rootfs.img"

# 使用环境变量部署
sudo -E ./pxe-deploy.sh --install
sudo -E ./pxe-deploy.sh --test
```

## 场景 13: 批量测试

```bash
#!/bin/bash
# batch-test.sh - 批量测试多个内核版本

KERNELS=(
    "./build/axvisor-v1"
    "./build/axvisor-v2"
    "./build/axvisor-v3"
)

for kernel in "${KERNELS[@]}"; do
    echo "测试内核: $kernel"
    
    # 更新内核文件
    sudo cp "$kernel" /var/lib/tftpboot/kernel
    
    # 测试启动
    sudo timeout 30 ./pxe-deploy.sh --test
    
    echo "内核 $kernel 测试完成"
    echo "---"
done
```

## 场景 14: 保存日志

```bash
# 保存完整日志
sudo ./pxe-deploy.sh --test 2>&1 | tee pxe-boot-$(date +%Y%m%d-%H%M%S).log

# 查看历史日志
ls -lh pxe-boot-*.log
```

## 场景 15: 性能测试

```bash
#!/bin/bash
# perf-test.sh - 性能测试脚本

# 部署环境
sudo ./pxe-deploy.sh --install

# 记录启动时间
START_TIME=$(date +%s.%N)

# 测试启动
sudo timeout 60 ./pxe-deploy.sh --test &
QEMU_PID=$!

# 等待启动完成
wait $QEMU_PID

END_TIME=$(date +%s.%N)

# 计算启动时间
ELAPSED=$(echo "$END_TIME - $START_TIME" | bc)
echo "启动耗时: $ELAPSED 秒"
```

## 常见问题解决

### Q1: 提示 "Address already in use"

```bash
# 查找并停止冲突服务
sudo systemctl stop tftpd-hpa
sudo killall in.tftpd
sudo ./pxe-deploy.sh --start
```

### Q2: 提示 "Permission denied"

```bash
# 确保使用 root 权限
sudo ./pxe-deploy.sh --install

# 或切换到 root 用户
sudo su -
./pxe-deploy.sh --install
```

### Q3: KVM 不可用

```bash
# 检查 KVM 支持
egrep -c '(vmx|svm)' /proc/cpuinfo

# 加载 KVM 模块
sudo modprobe kvm_intel  # Intel
sudo modprobe kvm_amd    # AMD

# 检查权限
ls -la /dev/kvm
sudo chmod 666 /dev/kvm
```

### Q4: 网络不通

```bash
# 检查 tap0 接口
ip link show tap0
ip addr show tap0

# 重新创建
sudo ip link set tap0 down
sudo ip tuntap del dev tap0 mode tap
sudo ./pxe-deploy.sh --start
```

## 最佳实践

1. **首次使用**: 先在测试环境验证，再在生产环境部署
2. **版本控制**: 保存不同版本的配置和内核文件
3. **日志记录**: 定期保存启动日志用于分析
4. **定期清理**: 定期清理旧的环境和临时文件
5. **安全考虑**: 在生产环境配置防火墙规则

## 进阶用法

### 自定义 iPXE 脚本

```bash
# 编辑 boot.ipxe
sudo vim /var/lib/tftpboot/boot.ipxe

# 添加更多内核参数
#!ipxe
kernel tftp://192.168.1.200/kernel console=ttyS0,115200n8 debug log_level=trace
boot

# 重启服务
sudo systemctl restart dnsmasq
```

### 集成到自动化系统

```bash
# 使用 Ansible
- name: Deploy PXE environment
  shell: |
    cd /opt/pxe
    ./pxe-deploy.sh --install
  become: yes

# 使用 Docker
FROM ubuntu:22.04
COPY pxe-deploy.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/pxe-deploy.sh
CMD ["pxe-deploy.sh", "--install"]
```

---

**提示**: 更多详细信息请参考 `PXE_DEPLOYMENT_GUIDE.md` 完整文档。
