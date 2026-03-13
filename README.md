# AxVisor PXE 启动环境

本目录包含通过 PXE 方式启动 AxVisor 内核的所有文件和工具。

## 文件说明

```
/code/pxe/
├── pxe-deploy.sh              # 自动化部署脚本（通用）
├── PXE_DEPLOYMENT_GUIDE.md    # 完整部署指南文档
├── README.md                  # 本文件
├── axvisor                    # AxVisor 内核文件
├── rootfs.img                 # rootfs 磁盘镜像
├── tftpboot/                  # TFTP 启动文件目录
│   ├── boot.ipxe             # iPXE 启动脚本
│   ├── kernel                # 内核副本
│   └── undionly.kpxe         # iPXE 引导程序
├── pxe_boot_validation.md     # PXE 启动验证报告
└── x86_64架构测试方案.md      # x86 架构测试方案文档
```

## 快速开始

### 1. 一键部署

```bash
# 完整安装 PXE 环境
sudo ./pxe-deploy.sh --install
```

### 2. 测试启动

```bash
# 使用 QEMU 测试 PXE 启动
sudo ./pxe-deploy.sh --test
```

### 3. 查看状态

```bash
# 查看 PXE 环境状态
sudo ./pxe-deploy.sh --status
```

### 4. 清理环境

```bash
# 清理 PXE 环境
sudo ./pxe-deploy.sh --clean
```

## 高级用法

### 自定义配置

```bash
# 使用自定义网段
sudo ./pxe-deploy.sh --install --network 192.168.100.0/24

# 指定自定义内核文件
sudo ./pxe-deploy.sh --install --kernel /path/to/custom/kernel

# 指定自定义 rootfs
sudo ./pxe-deploy.sh --test --rootfs /path/to/custom/rootfs.img
```

### 多次测试

```bash
# 仅重启服务（不重新配置）
sudo ./pxe-deploy.sh --start

# 多次测试启动
sudo ./pxe-deploy.sh --test
```

## 成功标志

成功启动后，您将看到以下输出：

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

## 故障排查

如遇问题，请查看完整文档：

```bash
# 查看详细部署指南
less PXE_DEPLOYMENT_GUIDE.md

# 查看服务日志
sudo journalctl -u dnsmasq -f

# 检查网络接口
ip addr show tap0

# 检查服务端口
sudo netstat -tuln | grep -E ':(67|69)\s'
```

## 系统要求

- **操作系统**: Ubuntu 22.04/24.04 LTS 或 Debian 系列
- **权限**: root 权限
- **硬件**: x86_64 处理器，支持硬件虚拟化（Intel VT-x 或 AMD-V）
- **软件**: QEMU 7.0+, dnsmasq 2.80+

## 适用场景

1. **虚拟机环境**: QEMU/KVM 虚拟机 PXE 启动
2. **物理机环境**: 真实 x86 硬件通过网络启动
3. **测试环境**: 自动化测试和持续集成
4. **开发环境**: 快速迭代和调试

## 参考文档

- [完整部署指南](PXE_DEPLOYMENT_GUIDE.md) - 详细的配置和故障排查
- [验证报告](pxe_boot_validation.md) - 本环境的验证结果
- [测试方案](x86_64架构测试方案.md) - x86 架构测试方案

## 支持

如有问题，请查看 `PXE_DEPLOYMENT_GUIDE.md` 中的故障排查章节，或查看系统日志。

---

**版本**: 1.0  
**更新日期**: 2026-03-13
