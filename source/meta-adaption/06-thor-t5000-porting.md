# 专题六：Meta Thor T5000（T264）移植适配、UPHY 与 CoE 专题指南

本文档面向同期推进的 **Meta Jetson Thor T5000（模组 `P3834-0008` / SoC `T264` / JetPack 7.2.1 R39.2.1）**，梳理 Thor 与 AGX Orin 的核心架构差异、CVM EEPROM 隔离与 PCIe C5 NVMe 启动全流程、三路实体以太网（`meta-thor-c5-eth`）UPHY 规划以及 NVIDIA R39.2 SIPL/CoE 在 Meta 载板上的适用性边界。

---

## 一、Jetson Thor（T264）vs AGX Orin（T234）核心差异速览

| 对比维度 | Meta AGX Orin（`T234`） | Meta Thor T5000（`T264`） |
| --- | --- | --- |
| **模组型号 & APX USB ID** | `P3701-0004` (`0955:7223`) / `P3701-0005` (`0955:7023`) | `P3834-0008`（FAB 400 / REV G.5，APX **`0955:7026`**） |
| **主存储介质** | 板载 eMMC 或 M.2 NVMe（C5） | 外置 M.2 NVMe SSD（PCIe **C5 Gen4 ×4**，16.0 GT/s） |
| **BPMP UPHY 划分** | 单套 `ODMDATA`（HSIO / NVHS / GBE） | 独立的 **UPHY0** 与 **UPHY1** 两组配置表 |
| **载板三路实体网口映射** | `end0`（MGBE0 10G）、`enP1p1s0`（C1 I210）、`end1`（原生 RGMII 88E1512） | **I210_0 走 C1**、**I210_1 走 C3**（经 U30 与 Orin 88E1512 复用 RJ45）、**10G 走 MGBE0 XFI → AQR113C** |
| **原生相机架构** | MIPI CSI-2 / NVCSI / VI5 + V4L2（Meta 8 路 GMSL2 已闭环） | **SIPL + UDDF + CoE**（Camera-over-Ethernet，IEEE 1722b 经 MGBE 零拷贝） |
| **独立工作目录** | `/home/ieit/jetson_flash/JP721/BSP` | `/home/ieit/thor-storage/BSP/Linux_for_Tegra`（480 GB 专用 SSD，通过软链接挂载到 `JP721/BSP/thor`） |

---

## 二、Thor 移植四大关键工程实践

### 1. CVM EEPROM 读取隔离与硬件勘误（C4 → C5）
- **CVM 隔离读通**：早期直接插在 Meta 载板上无法读取 Thor 模组 I²C1 的 CVM EEPROM；实测模组 `L53 (SYS_VIN_SV)` 为稳定 3.3 V，断开载板干扰支路后成功读出 `P3834-0008 / FAB 400 / REV G.5` 并进入临时 initrd 引导。
- **SSD 走线实测修正**：
  - 早期按旧图推测 SSD 走 PCIe C4，但默认配置与 Gen1 限速对照、更换 SSD 复测均报 `PCIe Controller-4 Link is DOWN`；
  - 改用独立诊断配置 `meta-thor-c5-probe`（切到 C5 + UPHY1 Config 7）后立即以 x4 建链枚举 `/dev/nvme0n1`，并随后获得 `meta_agx_1209.pdf` 原理图印证（F32/F33 参考时钟、L18/L19 PERST#/CLKREQ# 均走 C5）；
  - 正式配置 `meta-thor-c5` 恢复速率上限后实测协商 **PCIe Gen4 ×4（16.0 GT/s）**，耗时 6 分 11 秒完成 QSPI + 24 GiB NVMe APP 正式写入并成功冷启登录。

### 2. 专用盘空间规划与 `FileToFlash.txt` MD5 校验规则
- 生成 24 GiB 正式 APP 镜像时，打包阶段会产生多份中间镜像，主机建议至少预留 **30 GiB+** 可用空间（已迁移至 480 GB 专用 SSD `/home/ieit/thor-storage`）。
- **NVIDIA 校验冷知识**：`FileToFlash.txt` 对**大于 10 MiB** 的镜像文件记录的是**文件前 8 KiB 的 MD5**，而不是整文件 MD5，核对镜像完整性时须按此规则复算。

### 3. 三路实体以太网配置（`meta-thor-c5-eth`）与 UPHY 规划
`meta-thor-c5` 仅验证了 NVMe 启动，三路实体网卡在基础配置中处于关闭状态。核对 1209 原理图与 R39.2.1 Thor UPHY 表后，生成了已完成离线 DTB/BPMP/MB1 编译校验的 **`meta-thor-c5-eth`**：

| 网口 | Thor 通路 | UPHY 与硬件要点 |
| --- | --- | --- |
| **千兆口 1（I210_0）** | PCIe **C1**（`igb` 驱动） | UPHY0 Config 6/7 均带 C1；核查 R978/R979 100 MHz REFCLK、R984 PERST# 与供电 |
| **千兆口 2（I210_1）** | PCIe **C3**（`igb` 驱动） | **关键**：UPHY0 Config 7 将 lane 6/7 分给了 UFS，必须将 **BPMP UPHY0 改为 Config 6** 并清除 MB1 继承的 UPHY lane-owner；且该口与 Orin 88E1512 经 **U30 MUX** 复用 RJ45（Thor 路径要求 CPLD 置 `GBE_MUX_EN_N=0`、`GBE_MODE_SEL=1`） |
| **万兆口（10G）** | **MGBE0** XFI → **AQR113C** | 位于独立 **UPHY1（维持 Config 7，与 C5 共存）**；配置 Clause 45 MDIO（addr `0`）、10G XFI，按 T264 设计指南将 MDC/MDIO 两个 pad 切为 SFIO |

### 4. Meta 载板对 NVIDIA CoE（Camera-over-Ethernet）的适用性结论
- **原理**：R39.2 在 Thor 上主推 **SIPL + CoE**，用 **MGBE 控制器 + IEEE 1722b 协议 + Holoscan Sensor Bridge（HSB / CSI2Eth FPGA 桥接板）** 替代传统 VI/NVCSI，实现以太网相机原始帧零拷贝入内存。
- **Meta 载板评估**：
  - ✅ **插 Thor 时硬件可行**：Meta 载板已引出 **1 路 `MGBE0`（10GbE 电口）**，免改板即可外挂 HSB/CoE 相机聚合盒跑原生 SIPL CoE（另 2 路是 PCIe I210，**不能**走 MGBE 硬件 CoE 通路）。
  - ⚠️ **带宽边界**：10G 单口约可承载 4~8 路 1080p30 相机流，若业务网络也共用此 10G 口会竞争带宽；若未来需要多路 4K 高帧率 CoE，下一版载板需规划 25GbE / 多路 MGBE。
  - ❌ **插 Orin 时不适用也没必要**：Orin 原生走 MIPI CSI/VI，且 Meta 载板已自带闭环的 8 路原生 GMSL2。

---

## 三、Thor 打包、分阶段烧录与上板验收命令详解

### 3.1 离线生成与分阶段烧录 `meta-thor-c5-eth`（主机侧）
```bash
cd /home/ieit/thor-storage/BSP/Linux_for_Tegra

# 1. 核对离线 rootfs 默认用户是否已就绪
grep '^orin:' rootfs/etc/passwd

# 2. 第一阶段：仅打包生成 QSPI + 24 GiB NVMe 镜像（不写盘）
sudo ./tools/kernel_flash/l4t_initrd_flash.sh \
    --no-flash --sparse --showlogs -S 24GiB meta-thor-c5-eth internal

# 3. 让 Thor 手动进入 Force Recovery，确认枚举到 APX 0955:7026
lsusb -d 0955:7026

# 4. 第二阶段：写入 QSPI 与 NVMe（写完退出 RCY 并冷上电）
sudo ./tools/kernel_flash/l4t_initrd_flash.sh \
    --flash-only --showlogs meta-thor-c5-eth internal
```

### 3.2 上板冷启后验收命令（Thor 板端）
```bash
# 1. 通过 USB 虚拟网口登录并核对型号、内核与 NVMe 根分区
ssh orin@192.168.55.1
tr '\0' '\n' < /proc/device-tree/model
uname -a
findmnt -no SOURCE,FSTYPE,SIZE /          # 预期：/dev/nvme0n1p1 ext4 24G

# 2. 核对 PCIe C5 (NVMe Gen4 x4) 与 C1 / C3 (两颗 Intel I210) 枚举及 igb 绑定
lspci -nnk
sudo lspci -vvv | grep -Ei '^[0-9a-f]{4}:|LnkSta:'

# 3. 核对三路实体以太网接口与 MGBE0 AQR113C PHY 建链状态
ip -br link
sudo dmesg | grep -Ei 'nvethernet|aquantia|igb|pcie|uphy|nvme'

# 4. 对枚举出的三路网口分别检查协商速率与双向收发
sudo ethtool <10g口>
sudo ethtool <i210_0口>
sudo ethtool <i210_1口>                    # 若无链路，重点核查 U30 MUX 的 CPLD 选路电平
```
