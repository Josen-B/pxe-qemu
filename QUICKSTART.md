# 🚀 AxVisor PXE 快速入门指南

## 📋 前提条件

- ✅ Ubuntu 22.04/24.04 LTS 或 Debian 系统
- ✅ Root 权限
- ✅ 支持硬件虚拟化的 CPU (Intel VT-x / AMD-V)
- ✅ 已准备好的文件：
  - `axvisor` - AxVisor 内核文件
  - `rootfs.img` - rootfs 磁盘镜像

## ⚡ 5分钟快速部署

### 1️⃣ 一键部署 PXE 环境

```bash
# 赋予执行权限
chmod +x pxe-deploy.sh

# 执行完整部署（需要 root 权限）
sudo ./pxe-deploy.sh --install
```

### 2️⃣ 验证部署

```bash
# 查看 PXE 环境状态
sudo ./pxe-deploy.sh --status
```

### 3️⃣ 测试 PXE 启动

```bash
# 使用 QEMU 测试 PXE 启动
sudo ./pxe-deploy.sh --test
```

### 4️⃣ 观察启动过程

您将看到以下启动日志：

```
iPXE (PCI 00:02.0) starting execution...ok
net0: 192.168.1.111/255.255.255.0 gw 192.168.1.1
tftp://192.168.1.200/boot.ipxe... ok
tftp://192.168.1.200/kernel... ok

       d8888                            .d88888b.   .d8888b.
      d88888                           d88P" "Y88b d88P  Y88b
     ...

[  0.383303 0:2 axvisor:45] Starting virtualization...
NN   NN  iii               bb        OOOOO    SSSSS
...
Rust user shell
>>
```

## ✅ 成功标志

如果看到 `Rust user shell` 和 `>>` 提示符，说明 **PXE 启动成功**！

## 🔧 常用命令

```bash
# 查看帮助
./pxe-deploy.sh --help

# 查看状态
sudo ./pxe-deploy.sh --status

# 重启服务
sudo ./pxe-deploy.sh --start

# 清理环境（保留TFTP文件）
sudo ./pxe-deploy.sh --clean

# 完全清理（包括TFTP文件）
sudo ./pxe-deploy.sh --clean --force
```

## 📚 更多信息

- **完整文档**: `PXE_DEPLOYMENT_GUIDE.md`
- **使用示例**: `USAGE_EXAMPLES.md`
- **快速参考**: `QUICK_REFERENCE.md`
- **交付清单**: `DELIVERY_SUMMARY.md`

## 🆘 遇到问题？

### 问题 1: 端口被占用

```bash
sudo systemctl stop tftpd-hpa
sudo killall in.tftpd
sudo ./pxe-deploy.sh --start
```

### 问题 2: 权限不足

```bash
# 使用 sudo 或切换到 root
sudo -s
./pxe-deploy.sh --install
```

### 问题 3: KVM 不可用

```bash
# 检查 CPU 支持
egrep -c '(vmx|svm)' /proc/cpuinfo

# 加载 KVM 模块
sudo modprobe kvm_intel  # Intel CPU
sudo modprobe kvm_amd    # AMD CPU
```

### 查看详细日志

```bash
# 实时查看 dnsmasq 日志
sudo journalctl -u dnsmasq -f
```

## 🎯 下一步

- 阅读完整文档了解高级配置
- 尝试自定义网段和内核参数
- 集成到 CI/CD 流程
- 在真实硬件上测试

---

**🎉 恭喜！您已成功部署 PXE 启动环境！**
