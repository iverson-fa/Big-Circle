# 专题一：BSP 补丁工程、Pinmux/设备树与刷机原理实战指南

本文档面向 **Meta Jetson AGX Orin（32GB `P3701-0004` / 64GB `P3701-0005`）+ JetPack 7.2.1（L4T R39.2.1 / Linux `6.8.12-tegra`）**，系统整理 Jetson 启动链路、BCT/Pinmux/设备树核心概念、`patch_meta` 补丁工程化体系、单入口 SKU 自动识别以及标准/分阶段/批量刷机实操命令。

---

## 一、Jetson AGX Orin 启动全景与关键配置分层

Jetson 上电启动并不是“直接运行 Linux 内核”，而是经历多级 Bootloader 与硬件初始化，不同层的配置错误会表现为完全不同的故障：

```text
上电 / 复位
  │
  ▼
[1. BootROM (片内只读)] ──► 检测 Force Recovery 脚（拉低则进 USB APX 刷机模式）
  │
  ▼
[2. MB1 (Microboot 1)]  ──► 读取 MB1 BCT（核心：Pinmux 引脚复用 + GPIO 初始电平 + UPHY/安全策略）
  │                         └─ Meta 定制：tegra234-mb1-bct-pinmux-meta.dtsi
  ▼
[3. MB2 (Microboot 2)]  ──► 读取 MB2 Misc BCT（核心：CVM/CVB EEPROM 读取控制）、加载 BPMP-FW（时钟/电源/UPHY）
  │                         └─ Meta 定制：tegra234-mb2-bct-misc-meta.dts（关闭无 CVB EEPROM 读取）
  ▼
[4. UEFI (L4TLauncher)] ──► 读取 /boot/extlinux/extlinux.conf、加载 Kernel Image + DTB + Overlay DTBO
  │                         └─ Meta 定制：tegra234-meta-p3701-0004/0005.dtb
  ▼
[5. Linux Kernel 6.8]   ──► 按 DTB 探测全板外设驱动、挂载 Rootfs（eMMC / NVMe）
  │                         └─ Meta 定制：META_VERSION="0.2"、nvfancontrol、meta-fan-handoff、udev 规则
  ▼
[6. Systemd / 业务应用]
```

> **排障第一铁律**：改了 **Pinmux / GPIO 开机初值 / EEPROM 读取 / UPHY**，属于 **QSPI（MB1/MB2/BPMP）层**，只替换 `/boot/dtb` 不会生效，必须刷写 QSPI（或完整刷机）；只改外设驱动节点或相机 overlay，则属于 **Linux DTB / 内核模块层**，可在系统内直接替换或更新分区。

---

## 二、核心专业术语百科

| 术语 | 全称 / 含义 | 在 Meta 载板上的具体体现与注意点 |
| --- | --- | --- |
| **BSP / L4T** | Board Support Package / Linux for Tegra | NVIDIA 官方底包位于 `JP721/BSP/Linux_for_Tegra`，版本为 JetPack 7.2.1 / L4T R39.2.1（内核 `6.8.12-tegra`）。 |
| **BCT** | Boot Configuration Table（启动配置表） | 在内核运行前由 MB1/MB2 读取的底层硬件参数（Pinmux、GPIO 初始状态、DRAM、EEPROM 读取策略等）。 |
| **Pinmux & SFIO** | Pin Multiplexing / Special Function I/O | 芯片每个物理焊盘既可做普通 **GPIO**，也可复用为特定外设 **SFIO**（如 CAN、I²C、PCIe PERST、PWM、TACH）。若 Pinmux 没切到 SFIO 或落入 `unused` 态，Linux 驱动写得再对也无信号。 |
| **`E_IO_HV`** | 3.3 V 容限 / 高压电气配置位（PAD 寄存器 bit5） | 决定支持 3.3 V 容限的引脚工作在 3.3 V 容限开漏还是 1.8 V 推挽模式；须按芯片 TRM 具体 PAD 定义核对，不可凭经验套用。 |
| **DTS / DTSI / DTB / DTBO** | 设备树源文件 / 头文件 / 二进制 / 覆盖层 | `.dtsi` 被 `.dts` 多层 `#include`，经 `cpp` + `dtc` 编译成 `.dtb`。`.dtbo` 是动态覆盖层（Overlay），可通过 `fdtoverlay` 离线合并或由 UEFI 在启动时动态叠加。 |
| **CVM vs CVB EEPROM** | Carrier/Module EEPROM（模组 vs 载板信息存储器） | **CVM** 在 Orin 核心模组上（`i2c-0` `0x50`），记录型号、SKU、MAC 等，**必须保留读取**；**CVB** 在载板上（`0x56`），Meta 载板未贴 CVB EEPROM，因此必须在 MB2 BCT 中将 `cvb_eeprom_read_size = <0>`，否则启动报错卡死。 |
| **SKU** | Stock Keeping Unit（模组规格代码） | AGX Orin 32GB 为 **`P3701-0004`**（SKU=`0004`，APX `0955:7223`）；64GB 为 **`P3701-0005`**（SKU=`0005`，APX `0955:7023`）。 |
| **ODMDATA & UPHY** | 高速 SerDes 物理通道分配字 | 决定芯片内部 HSIO / NVHS / GBE 高速差分通道分别分给 PCIe、USB3 还是 10G MGBE。Meta Orin 使用 `gbe-uphy-config-22,hsstp-lane-map-3,nvhs-uphy-config-0,hsio-uphy-config-0,gbe0-enable-10g`（实机读回 `0x00584000`）。 |
| **Force Recovery / APX** | 强制恢复刷机模式 | 断电 → 按住 RECOVERY 键 → 上电 → 松开，主机通过 USB 识别到 NVIDIA APX 设备（`0955:7223` / `7023` / `7026`）后即可烧录。 |
| **`flash.sh` vs `l4t_initrd_flash.sh`** | 传统 TegraFlash vs Initrd 网络刷机 | 传统 `flash.sh` 适合单写内部 eMMC/QSPI；`l4t_initrd_flash.sh` 先向板子下发临时 Linux initrd，经 USB 虚拟网卡 (`usb0`) + NFS 写盘，支持 NVMe 外盘、磁盘加密、A/B 分区及 `--massflash` 批量烧录。 |
| **Massflash** | 产线批量烧录包 | 用 `--no-flash --massflash N` 一次生成脱离完整 BSP 源码的独立压缩包（如 `mfi_meta64.tar.gz`），发给产线/同事直接解压烧录。 |
| **`META_VERSION`** | Meta 离线 rootfs 版本标识 | 记录在 `/etc/os-release` 中的自定义字段（基线 `0.1` → 加入 GPIO15 风扇接管后为 `0.2`），每轮离线 rootfs 内容更新递增，确保交付可追溯。 |

---

## 三、Meta `patch_meta/` 三道工程化质量防线

为了让 Meta 载板与同仓库的 EIS860 彻底隔离、做到可审计和零误刷，我们在 `JP721/patch_meta/` 建立了三层防线：

### 1. 先沙箱预检，后幂等落盘（`patch_meta/cfg.sh`）
- **沙箱预检（防污染）**：运行 `cfg.sh` 时，先用 `mktemp -d` 建临时目录，由内嵌 Python 解析补丁头部的 `--- a/`、`+++ b/`，**仅拷贝受影响的十几个源码文件**到临时目录完整试打全部 10 个 BSP 补丁（严格 `--fuzz=0`）并只读校验风扇安装器。只要有任何 1 处冲突即立刻中止并清理临时目录，**真实 BSP 一个字节都不动**。
- **幂等落盘（可反复执行）**：每个补丁在写入前先做反向 `--dry-run --reverse` 检测，已打过则 `[SKIP]` 跳过；`carrier_applied` 甚至会在临时副本里逐层试回退后续增量补丁来精准判断基础载板补丁是否已合入。重复执行 1 次和 10 次结果完全一致。

### 2. 全量一致性审计（防“幽灵改动”）
- 曾从未经触碰的官方 `kernel_oot_modules_src.tbz2` 全新解压并运行 `cfg.sh`，将 **6,745 个原始源码文件及全部补丁目标** 与开发机真实 `BSP/Linux_for_Tegra/source` 逐字节比对 100% 一致，证明所有代码改动均已规范收编入补丁，无遗漏手改文件。

### 3. 自动化静态守卫（`patch_meta/validate.py`）
- 直接调用 `cpp` + `dtc` 将 **32G/64G 两套 Linux DTB、MB1 pinmux BCT、MB2 misc BCT** 编译为最终二进制 `.dtb`，再用 Python 解析二进制 FDT 节点，执行 **192 项硬性断言**（检查最终生效值，彻底消除 `#include` 覆盖盲区）：
  - 型号名、eMMC 开/SD 关、PCIe C1/C5 开且 C4 关、无多余电源 GPIO 占用；
  - USB3-0/1/2 与 USB2-1/2/3 配对、更新口 `usb2-0` 为 `peripheral + usb-role-switch`；
  - MGBE AQR113C 强制 XFI 10G 与三路 LED、原生 HDMI DCB 二进制头、`GPIO20` 低有效使能；
  - 双路原生 CAN 开启、冲突 `spidev` 关闭、MB2 关闭 CVB 读取但保留 CVM；
  - **26 项 Pinmux 覆盖规则**（`pinmux-overrides.json`）逐脚核对功能/上下拉且未落入 `unused` 态。

### 4. 单入口自动识别 SKU（`boards/meta/meta.conf`）
- 合并分散配置为单一 `meta.conf`（保留 `meta32` / `meta64` 兼容别名）。刷机时 `update_flash_args()` 读取模组 EEPROM 返回的 `${board_sku}`：
  - `0004` → 自动切 `tegra234-meta-p3701-0004.dtb`（32GB）；
  - `0005` → 自动切 `tegra234-meta-p3701-0005.dtb`（64GB）；
  - 遇到未知 SKU 或 `meta32/meta64` 与实插模组不符 → 直接报错拦截防呆。

---

## 四、经典踩坑案例：软件 `reboot recovery` 后 APX 失联

- **现象**：标准 `flash.sh` 与 `l4t_initrd_flash.sh` 在首次读取完模组 EEPROM 后，主机通过 MB2 Applet 下发 `tegrarcm_v2 --reboot recovery`；USB 断开后设备未重新枚举 APX，导致后续阶段报返回码 8 或 `No device on specified bus-port`。
- **现行规避方案（分阶段刷机）**：
  1. 用 `--no-flash` 在主机侧离线生成完整刷机包；
  2. 手动断电 → 按住 RECOVERY → 上电重新进入 APX；
  3. 用 `--flash-only`（initrd）或 `bootloader/flashcmd.txt`（flash.sh）直接写盘。
- **硬件/CPLD 协同测点**：对比“失败软重启”与“手动进 Recovery”两种场景下的模组供电、`SYS_RESET_N`、`L10 (FORCE_RECOVERY_N)` 与 `J7 USB2` 信号波形。

---

## 五、常用实操与验证命令详解

### 5.1 补丁预检、应用与 192 项静态校验（主机侧）
```bash
cd /home/ieit/jetson_flash/JP721

# 1. 只读沙箱体检（不改写真实 BSP，1 秒内验证 10 个补丁与风扇配置是否冲突）
./patch_meta/cfg.sh --check

# 2. 正式幂等应用 Meta 全部补丁、BCT、刷机配置与离线 rootfs 服务
sudo ./patch_meta/cfg.sh

# 3. 运行 192 项 DTB/BCT 静态约束守卫（编译 32G/64G DTB + MB1/MB2 BCT 并校验）
python3 ./patch_meta/validate.py
```

### 5.2 主菜单与分阶段刷机命令（主机侧）
```bash
# 确认模组是否处于 Force Recovery (APX) 模式
# 32GB Orin = 0955:7223，64GB Orin = 0955:7023
lsusb | grep -i nvidia

# 方式 1：使用项目统一交互菜单（推荐：菜单 5 烧录，5→3 为 NVMe 分阶段）
cd /home/ieit/jetson_flash/JP721
sudo ./flash.sh

# 方式 2：eMMC 分步烧录（以 64GB meta64 为例，32GB 改为 meta32）
cd /home/ieit/jetson_flash/JP721/BSP/Linux_for_Tegra
sudo ./flash.sh --no-flash meta64 internal        # 若复用已有 system.img 可加 -r
# ---> 手动断电、按住 RECOVERY 上电，确认 lsusb 看到 APX 后执行：
cd /home/ieit/jetson_flash/JP721/BSP/Linux_for_Tegra/bootloader
sudo bash ./flashcmd.txt

# 方式 3：eMMC initrd 续刷（已生成镜像后手动重进 Recovery）
cd /home/ieit/jetson_flash/JP721/BSP/Linux_for_Tegra
sudo ./tools/kernel_flash/l4t_initrd_flash.sh --flash-only --showlogs --network usb0 meta internal

# 方式 4：解压批量烧录包执行烧录（必须显式带板型与存储位置参数！）
tar -xpf mfi_meta64.tar.gz && cd mfi_meta64
sudo ./tools/kernel_flash/l4t_initrd_flash.sh \
    --network usb0 --flash-only --massflash 1 --showlogs meta64 internal
```

### 5.3 刷机后板端基线核对命令（板端）
```bash
# 1. 核对板型型号、内核版本、META_VERSION 与根分区所在介质（mmcblk0p1=eMMC / nvme0n1p1=SSD）
tr '\0' '\n' < /proc/device-tree/model
uname -a
grep '^META_VERSION=' /etc/os-release
findmnt -no SOURCE,FSTYPE,SIZE /

# 2. 检查当前生效的启动项与加载的 DTB
cat /boot/extlinux/extlinux.conf
dmesg | grep -i "DTS File Name"

# 3. 检查运行态 BPMP UPHY 配置（Meta Orin 预期为 0x00584000）
sudo cat /sys/kernel/debug/bpmp/debug/uphy/config 2>/dev/null || \
    sudo dmesg | grep -i uphy

# 4. 反编译检查板端当前实际生效的设备树节点（排查 #include 覆盖最可靠手段）
dtc -I fs -O dts /proc/device-tree 2>/dev/null | grep -n -A 10 "ethernet@6800000"

# 5. 检查内核日志启动阶段报错与服务状态
sudo dmesg -l err,crit,alert,emerg
systemctl --failed
```
