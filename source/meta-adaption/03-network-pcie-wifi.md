# 专题三：高速网络（10G/RGMII）、PCIe C1/I210 与 Wi-Fi 调试实战指南

本文档面向 **Meta Jetson AGX Orin（JetPack 7.2.1 / L4T R39.2.1）**，系统整理四大网络通路（10G 万兆 `end0`、PCIe C1 / I210 `enP1p1s0`、原生千兆 `end1`、USB/板载 Wi-Fi）的硬件架构、核心术语、典型硬软协同排障案例及详注实测命令。

---

## 一、Meta 载板四大网络通路拓扑总览

| Linux 接口 | SoC 控制器 / 总线 | 外置芯片 | 物理速率与实测成果 | 关键 BSP 补丁 / 配置 |
| --- | --- | --- | --- | --- |
| **`end0`** | `6800000.ethernet`（MGBE0 / XFI） | Aquantia **AQR113C**（MDIO addr `0`） | 10000 Mb/s 全双工；Meta-A/B 直连 TCP 四流 **8.447 / 9.060 Gb/s**（0 重传、0 错包） | `jp7-meta-aqr113c.patch` + `jp7-meta-aqr113c-dtb.patch` |
| **`enP1p1s0`** | `14100000.pcie`（PCIe C1 / HSIO lane3） | Intel **I210**（`8086:1533`，`igb` 驱动） | PCIe Gen1 x1（2.5 GT/s），1000 Mb/s 全双工；64 MiB TCP SHA256 **937.2 / 932.1 Mb/s** | `jp7-meta-pcie-debug.patch`（含 15 s APPL 观察窗） |
| **`end1`** | `2310000.ethernet`（EQOS / RGMII） | Marvell **88E1512**（MDIO addr `0`） | 1000 Mb/s 全双工；网关、公网 `1.1.1.1`、DNS、HTTPS 200 通过 | `jp7-meta-phy-reset.patch`（`H5/PG.05` 复位） |
| **`wlx...`** | USB2/USB3（外接 / 板载 U27） | **MT7921U**（`0e8d:7961`）/ 板载 **WXT23M2001** | MT7921U 5 GHz 隐藏 Wi-Fi、DHCP/DNS/HTTPS 200 通过；板载 U27 未枚举已由 CPLD 修正 | `boards/meta/defconfig` 开启 `CONFIG_FW_LOADER_COMPRESS_ZSTD=y` |

---

## 二、核心专业术语百科

### 2.1 以太网与 PHY 层术语

| 术语 | 全称 / 含义 | 在 Meta 载板上的具体作用与排障要点 |
| --- | --- | --- |
| **MGBE & XFI (`10gbase-r`)** | Multi-Gigabit Ethernet / 10G 串行接口 | Orin 万兆 MAC（`6800000.ethernet`）与 AQR113C 之间的高速 SerDes 接口；**MAC 端与 PHY 端的速率模式必须一致**（本板强制统一为 **XFI 10G + Pause 速率适配**）。 |
| **Clause 22 vs Clause 45 MDIO** | 以太网 PHY 寄存器管理总线协议 | 传统千兆 PHY（如 88E1512）走 Clause 22（5 位寄存器地址）；10G PHY（如 AQR113C）走 **Clause 45**（分 MMD 设备号 + 16 位寄存器地址，如 `30:0x031c`）。 |
| **PCS Block Lock** | 物理编码子层块锁定 | 10GBASE-R 链路层 64B/66B 帧定界成功标志；只有 PCS 锁定后才会有有效以太网帧收发。 |
| **EQOS & RGMII** | Ethernet QoS MAC / 精简千兆介质独立接口 | Orin 原生千兆控制器（`2310000.ethernet`）通过 RGMII 连接 Marvell 88E1512；复位脚为 `H5 / PG.05`。 |
| **TDR（`ethtool --cable-test`）** | Time-Domain Reflectometry（时域反射测距） | PHY 内置的网线诊断功能：向 4 对双绞线发射测试脉冲并测量反射波，直接报告每对线是 `OK`、开路（`Open`）还是短路（`Short`），并精确给出故障距离（米）。 |

### 2.2 PCIe 与 UPHY 高速总线术语

| 术语 | 全称 / 含义 | 在 Meta 载板上的具体作用与排障要点 |
| --- | --- | --- |
| **UPHY** | Universal PHY（通用高速物理层） | SoC 内部共享的高速差分通道池，通过 `ODMDATA` 分配给 PCIe、USB3、MGBE。Orin 运行态 `0x00584000` 表示 HSIO0/NVHS0/GBE22（HSIO lane3 归 C1，NVHS 归 C5）。 |
| **Root Port (RP) vs Endpoint (EP)** | PCIe 主控根端口 vs 从设备端点 | Orin 作为主机控制 I210（C1）和 NVMe SSD（C5）时工作在 **RP 模式**。 |
| **PCIe 侧带信号** | `REFCLK` / `PERST#` / `CLKREQ#` | PCIe 建链除高速 TX/RX 差分数据外，还必须配齐同控制器的 100 MHz 参考时钟、复位信号与时钟请求信号；**三者与数据通道跨控制器混接必定无法建链**。 |
| **LTSSM & `L0`** | Link Training and Status State Machine | PCIe 链路训练状态机；`Detect → Polling → Configuration → L0`，进入 **`L0`** 才代表物理建链成功。 |
| **APPL 寄存器** | Tegra PCIe Application 层控制/状态寄存器 | 驱动 `pcie-tegra194` 内部状态观测口（`APPL_DEBUG`、`APPL_LINK_STATUS`）；实测 C1 建链时 `APPL_DEBUG=0x88`（`L0`）、`APPL_LINK_STATUS=0x3`。 |
| **AER** | Advanced Error Reporting（PCIe 高级错误报告） | 监控 PCIe 链路可纠正（Correctable）与不可纠正（Uncorrectable）硬件误码，长稳吞吐测试前后增量必须为 `0`。 |

### 2.3 Linux 固件加载与无线术语

| 术语 | 含义 | 说明 |
| --- | --- | --- |
| **Kernel Firmware Loader & `.bin.zst`** | 内核固件加载器与 ZSTD 压缩固件 | Ubuntu Noble rootfs 下 `/lib/firmware/mediatek/` 中的固件默认以 `.bin.zst` 压缩存放；若内核未开启 `CONFIG_FW_LOADER_COMPRESS_ZSTD=y`，驱动请求 `.bin` 时会报错误码 `-2 (ENOENT)`。 |
| **BSS / BSSID / 隐藏 SSID** | 无线基本服务集 / AP MAC / 不广播名称的网络 | 连接隐藏 5 GHz Wi-Fi 时需显式指定 `hidden yes`、BSSID 与频段/信道。 |

---

## 三、四大经典实战排障案例复盘

### 案例 1：10G 万兆网口（AQR113C）1G 档不通 & 网口灯不亮
1. **现象**：AQR113C MDIO 通信正常，但接千兆对端不通且网口 LED 不亮。
2. **定位**：
   - 读 PHY Clause 45 寄存器 `30:0x031c = 0x0106`，发现 PHY 在 1G 铜缆速率下默认切到 **XFI 5G**，而 Orin MGBE0 固定工作在 **XFI 10G**，双方 PCS 无法锁定；
   - 查 LED 寄存器全为 `0`，同时在内核 Aquantia 驱动中发现解析设备树 `aquantia,led-mode` 数组存在**索引解析 Bug**。
3. **解决**：
   - 临时写 `30:0x031c = 0x0100`（强制 XFI 10G + Pause 速率适配）后 4 秒即锁定建链；
   - 固化 `jp7-meta-aqr113c.patch` 与 `jp7-meta-aqr113c-dtb.patch`（强制 XFI 10G + LED0 活动 / LED1 10G / LED2 1G）；
   - Meta-A/B 万兆直连四流 TCP 跑出 **8.447 / 9.060 Gb/s**（0 重传、0 CRC 错误）。

### 案例 2：PCIe C1 / I210 不枚举（经典硬件 C1/C0 错配定位）
1. **现象**：`lspci` 为空，内核报 `Phy link never came up`，EE 实测模组侧 `F16/F17` 无 100 MHz 时钟、`B9` 无复位。
2. **定位过程**：
   - 核对 BPMP UPHY 为 `0x00584000`（HSIO lane3 正确归属 C1）；
   - 新增 `jp7-meta-pcie-debug.patch` 在释放 PERST 后保留 **15 秒 APPL 观察窗**供示波器同步量测，EE 意外发现未使用的 **`D48/D49` 有时钟活动**；
   - 复核 NVIDIA 设计指南表 7-14 ~ 7-16，揭露致命避坑铁律：**模组引脚名里的数字 ≠ SoC 控制器编号**！
     - 原理图给 I210 的 TX/RX（`G35/G34, B33/B32`）属于 **C1**；
     - 但原理图接的 `F16/F17`（REFCLK）、`B9/PK1`（PERST）、`D9/PK0`（CLKREQ）全属于 **C0**；
     - **C1 真正的专用侧带脚是 `D49/D48`（REFCLK）、`B36/PK3`（PERST）、`B37/PK2`（CLKREQ）**。
3. **闭环**：硬件改线对齐 C1 后立刻 Gen1 x1 建链、`igb` 绑定，MTU1500 与 64 MiB 双向 TCP SHA256 逐字节一致（`937.2 / 932.1 Mb/s`、AER 增量 0）。

### 案例 3：`end1` 有线口突然失联（TDR 测距秒定位）
1. **现象**：原正常工作的 `end1`（`192.168.3.2`）突然无法 SSH。
2. **定位**：通过 USB 虚拟网口 `l4tbr0`（`192.168.55.1`）登录后执行 `sudo ethtool --cable-test end1`，88E1512 TDR 直接报 **4 对线在 5.6–6.4 m 处开路**，立刻锁定为网线接头松动而非软件故障，插紧即恢复。

### 案例 4：USB Wi-Fi（MT7921U）固件加载报错 `-2` & 板载 U27 未枚举
1. **MT7921U**：内核已加载 `mt7921u` 但报固件 `-2`，查明 rootfs 存放的是 `.bin.zst` 压缩固件；在 `boards/meta/defconfig` 开启 `CONFIG_FW_LOADER_COMPRESS=y` 与 `CONFIG_FW_LOADER_COMPRESS_ZSTD=y` 后彻底根治。
2. **板载 U27（WXT23M2001）**：前期 `lsusb` 仅见双 Hub 无无线设备，经协同核查定位为 CPLD 程序问题，后续更新 CPLD 程序后已修正。

---

## 四、详注测试与排障命令清单

### 4.1 有线网口状态、错包与 TDR 测线
```bash
# 1. 查看所有网卡 IP、链路状态与速率
ip -br addr
ip -br link
sudo ethtool end0          # 预期：Speed: 10000Mb/s, Duplex: Full, Link detected: yes
sudo ethtool end1          # 预期：Speed: 1000Mb/s, Duplex: Full, Link detected: yes
sudo ethtool enP1p1s0      # Intel I210（PCIe C1），预期 1000Mb/s Full

# 2. 查看底层硬件错包/CRC/丢包统计（压测前后做差值，增量应全为 0）
sudo ethtool -S end0 | grep -Ei 'err|drop|crc|fail|timeout|reset'
ip -s link show end0

# 3. 物理网线开路/短路 TDR 测距（88E1512 / I210 支持）
sudo ethtool --cable-test end1

# 4. 指定单一网口验证外网与 HTTPS（防止流量偷偷借道 USB l4tbr0）
ping -I end1 -c 5 1.1.1.1
ping -I enP1p1s0 -M do -s 1472 -c 20 192.168.3.1   # MTU 1500 不分片测试
curl --noproxy '*' --interface end1 -I https://www.baidu.com
```

### 4.2 10G 万兆直连吞吐压测（`iperf3`）
```bash
# [Meta-B 服务端，192.168.4.2] 启动 iperf3 服务
iperf3 -s -B 192.168.4.2

# [Meta-A 客户端，192.168.4.1] 显式绑定源地址，4 流并行、忽略前 2 秒预热、测 10 秒
# 正向（A -> B）：
iperf3 -c 192.168.4.2 -B 192.168.4.1 -P 4 -O 2 -t 10
# 反向（B -> A，加 -R）：
iperf3 -c 192.168.4.2 -B 192.168.4.1 -P 4 -O 2 -t 10 -R
# 同时双向满载（加 --bidir）：
iperf3 -c 192.168.4.2 -B 192.168.4.1 -P 4 -O 2 -t 60 --bidir
```
- **参数要点**：`-B` 绑定源 IP + `ip route get 192.168.4.2` 确保流量确实走 `end0` 万兆口；关注汇总的 `Retr`（重传次数应为 0）与实测后 `ethtool -S end0` 错误增量。

### 4.3 PCIe 枚举、速率协商与 AER 错误检查
```bash
# 1. 查看所有 PCIe 设备及驱动绑定（I210 为 0001:01:00.0，8086:1533，驱动 igb）
lspci -nnk

# 2. 查看精准链路能力（LnkCap）与当前协商状态（LnkSta：速度 + 通道宽）及 AER 错误
sudo lspci -vvv -s 0001:01:00.0 | grep -Ei 'LnkCap|LnkSta|UESta|CESta'

# 3. 过滤内核 PCIe C1/C5 建链日志与 APPL 诊断信息
sudo dmesg | grep -Ei 'tegra194-pcie|14100000|META-PCIE|igb|nvme|aer'
```

### 4.4 Wi-Fi 枚举、压缩固件核对与连接测试
```bash
# 1. 查看 USB Wi-Fi 设备与驱动加载日志（排查固件 -2 报错）
lsusb
sudo dmesg | grep -Ei 'mt7921|firmware|wlan|wlx'

# 2. 核对当前内核是否已启用 ZSTD 压缩固件支持
zgrep -E 'CONFIG_FW_LOADER_COMPRESS|CONFIG_MT7921U' /proc/config.gz

# 3. 扫描并连接普通或隐藏 5 GHz Wi-Fi（以 NetworkManager nmcli 为例）
nmcli dev status
nmcli dev wifi list --rescan yes
# 连接隐藏网络：
sudo nmcli dev wifi connect "<SSID>" password "<PWD>" hidden yes ifname <wlx接口>

# 4. 查看无线信号强度（dBm）、频段与绑定接口联网测试
iw dev <wlx接口> link
curl --noproxy '*' --interface <wlx接口> -I https://example.com
```
