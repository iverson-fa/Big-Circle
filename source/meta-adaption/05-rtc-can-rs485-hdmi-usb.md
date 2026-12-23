# 专题五：载板 RTC、双路 CAN、RS485、HDMI、USB 与 I²C 总线实战指南

本文档面向 **Meta Jetson AGX Orin（JetPack 7.2.1 / L4T R39.2.1）**，系统整理全板 I²C 总线映射与工具详解、载板外置 RTC（AU1901C）、双路 CAN（`can0/can1`）、RS485（J22/UART1）、HDMI 与 USB 拓扑的原理、经典踩坑案例及详注实测命令。

---

## 一、全板 I²C 总线映射与 `i2c-tools` 详解

### 1.1 Meta 载板 I²C 控制器与 Linux 总线速查表
调试时优先核对 **SoC 控制器物理基地址**（`cat /sys/class/i2c-adapter/i2c-X/name`），避免因原理图编号与 Linux 总线号差 1 而看错总线：

| 原理图模组信号 | 模组引脚 SCL / SDA | Tegra 控制器 | Linux 接口 | 挂载器件与地址（7 位） |
| --- | --- | --- | --- | --- |
| `I2C1_CLK / DAT` | K5 / L8 | `3160000.i2c` | **`/dev/i2c-0`** | 模组 EEPROM 24C02 (`0x50`)、PoC 芯片 **MAX20087** (`0x28` J12 / `0x29` J15) |
| `I2C2_CLK / DAT` | J61 / K61 | `c240000.i2c` | **`/dev/i2c-1`** | 载板外置 RTC **AU1901C** (`0x6f`，SRAM `0x57`)、功率计 INA3221 (`0x40`/`0x41`) |
| `I2C3_CLK / DAT` | F53 / E53 | `3180000.i2c` | **`/dev/i2c-2`** | 4 颗 GMSL 解串器 **MAX9296A** (`0x48`/`0x4a`/`0x68`/`0x6c`) 及远端串行器/ISP 别名 |
| `I2C4_CLK / DAT` | D61 / E60 | `c250000.i2c` | **`/dev/i2c-7`** | CPLD / MCU `I2C0` 支路 |
| `I2C5_CLK / DAT` | A53 / C53 | `31e0000.i2c` | **`/dev/i2c-8`** | 1209 原理图未接载板器件 |
| 其他系统总线 | — | `3190000` / BPMP / `31b0000` / `31c0000` | `i2c-3 / 4 / 5 / 6` | DP1 AUX、BPMP 管理总线（含模组 `rtc0` `4-003c`）、HDMI DDC (`i2c-5`)、DP0 AUX |

### 1.2 `i2c-tools` 核心工具与安全使用规范
- **`i2cdetect`**：列举总线与扫描从机。`-l` 列出全部适配器；`-y` 免交互；`-r` 使用更安全的 SMBus 读字节探测（避免默认 Quick Write 误改未知器件寄存器）。
- **`i2cget` / `i2cset` / `i2cdump`**：适合简单的 **8 位寄存器地址**单字节读写或全表导出（注意：`UU` 表示已被内核驱动绑定，调试排查非必要不加 `-f` 写寄存器）。
- **`i2ctransfer`（核心推荐）**：支持**任意长度组合事务（Repeated START）**与 **16 位寄存器地址**（如 MAX9296A 必须用 `w2`，AU1901C 必须用 `w1 ... rN` 组合读）。

```bash
# 1. 列出所有 I2C 总线及其控制器物理地址
i2cdetect -l

# 2. 仅定点安全探测单个地址（以 AU1901C 0x6f 为例，避免盲目全总线扫描）
sudo i2cdetect -y -r 1 0x6f 0x6f

# 3. 8 位地址组合事务读（w1 写 1 字节寄存器指针 + Repeated START + r2 读 2 字节）
sudo i2ctransfer -y 1 w1@0x6f 0x0f r2

# 4. 16 位地址强制只读（以 MAX9296A 0x68 读寄存器 0x0013 为例）
sudo i2ctransfer -f -y 2 w2@0x68 0x00 0x13 r1
```

---

## 二、载板外置 RTC（AU1901C，`/dev/i2c-1` `0x6f`）

### 2.1 关键专业概念与避坑要点
1. **区分模组 `rtc0` 与载板 U32**：Linux `/sys/class/rtc/` 下的 `rtc0` 是 Orin 模组电源芯片（`nvvrs-pseq-rtc`，位于 BPMP `4-003c`），`rtc1` 是 SoC 内部 `tegra_rtc`；**不能把 `rtc0` 读数正常误当成载板外置 RTC 通过**。
2. **7 位地址 vs 8 位地址**：规格书中的 `0xde / 0xdf` 是带读写位的 8 位地址；Linux 工具统一传 **7 位地址 `0x6f`**（备用 128 B SRAM 地址为 `0x57`）。
3. **经典踩坑：拆分 STOP 事务导致读全零/错位 → 必须使用 Repeated START 组合事务**：
   - 早期将“写寄存器地址”与“读数据”拆成两次独立 I²C 传输（中间发 STOP）时，实机读出首字节异常、连续读错位且 `STATUS` 误报全零；
   - 改为单次 `I2C_RDWR` 组合事务（中间发 **Repeated START**，`i2ctransfer -y 1 w1@0x6f <reg> r<N>`）后，稳定读回 `VERSION=0x10`、`VENDOR_ID=0x03`、`STATUS=0xe6`。
4. **交错日历寄存器（禁止 7 字节连写）**：`0x00=秒`、`0x01=闹钟秒`、`0x02=分`、`0x03=闹钟分`、`0x04=时`、`0x05=闹钟时`、`0x06=星期`、`0x07=日`、`0x08=月`、`0x09=年`。直接从 `0x00` 连续写 7 字节会写坏闹钟寄存器！
5. **双 I²C 口写权限（`CONTROL 0x0a` bit0 `TWO`）与 W0C 状态位**：
   - AU1901C 的主口（SCL1/SDA1）接 Orin，次口（SCL2/SDA2）接 MCU；`TWO=0` 表示写时间权限归 MCU，`TWO=1` 归 Orin。我们的同步程序校时时临时取权、校完立即归还 `TWO=0` 且不改闹钟与时间格式（BCD/12h）。
   - `STATUS (0x0b)` 的 `AF/OF/RTCF/CIF` 为 **Write-0-to-Clear（写 0 清除、写 1 保持）**，清 `OF/RTCF` 时须保持 `AF` 不被误清。

### 2.2 AU1901C 常用调试与同步命令
```bash
# 定义组合事务读写辅助函数
rtc_read()  { sudo i2ctransfer -y 1 w1@0x6f "$1" "r${2:-1}"; }

# 1. 只读核对版本/厂商 ID（预期 0x10 0x03）、控制、状态与电池检测寄存器（0x1e）
rtc_read 0x0f 2     # VERSION=0x10, VENDOR_ID=0x03
rtc_read 0x0a       # CONTROL（如 0x00 = 运行/BCD/12h/权限归MCU）
rtc_read 0x0b       # STATUS（如 0xe6 / 校时后 0x86）
rtc_read 0x1e       # VBAT_DET_CTRL（电池检测控制，注意地址是 0x1e）

# 2. 使用项目只读解析工具查看日历、状态与连续走时（自动校验 VENDOR_ID=0x03）
sudo python3 Meta/rtc/au1901_rtc_read.py read
sudo python3 Meta/rtc/au1901_rtc_read.py status
sudo python3 Meta/rtc/au1901_rtc_read.py watch --count 5 --interval 1

# 3. 使用项目双向同步程序（先 --dry-run 预演，确认无误再实写）
sudo python3 Meta/rtc/au1901_ntp_to_rtc.py --dry-run     # 检查 NTP 同步态并预演写入 UTC
sudo python3 Meta/rtc/au1901_ntp_to_rtc.py               # 正式将 NTP UTC 写入 AU1901C
sudo python3 Meta/rtc/au1901_rtc_to_system.py --dry-run  # 离线场景从 AU1901C 恢复系统时间
```

---

## 三、双路 CAN（`can0` / `can1`，J22 引脚 1~4）

### 3.1 核心架构与经典排障复盘
- **硬件映射**：`can0` = `c310000.mttcan`（J22 脚 1/2 `CAN0_H/L`）；`can1` = `c320000.mttcan`（J22 脚 3/4，经 CPLD `CAN_SEL / CAN_MUX_EN_N` 复用）。
- **分步排查路径（极佳排障范式）**：
  1. **控制器内部回环（先证软件和 SoC 完好）**：不依赖外线和收发器，开 `loopback on` 测 500 kbit/s 100/100 帧 0 错误 → 排除驱动与时钟问题；
  2. **CPLD 选路更新**：更新 CAN1 复用逻辑后，125 / 250 kbit/s 实线双向通过，但 500 kbit/s 首帧超时并捕到 **位填充错误（Bit-stuffing）与 ACK 分隔符错误**；
  3. **补焊 120 Ω 终端电阻**：高速 500 kbit/s 下无终端匹配导致总线反射畸变；焊上终端电阻后，**250 & 500 kbit/s 双向各 100/100 帧 0 错误全部闭环**。

### 3.2 SocketCAN 常用测试与排错命令
```bash
# 1. 核对 CAN 控制器映射与接口状态
ip -details -statistics link show can0
ip -details -statistics link show can1

# 2. 控制器内部回环测试（不依赖外接线，验证 SoC + 驱动）
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 loopback on
sudo ip link set can0 up
candump can0 &
cansend can0 123#1122334455667788
sudo ip link set can0 down

# 3. 实体总线 500 kbit/s 双向收发配置（务必关闭 loopback）
sudo ip link set can0 down && sudo ip link set can1 down
sudo ip link set can0 type can bitrate 500000 restart-ms 100
sudo ip link set can1 type can bitrate 500000 restart-ms 100
sudo ip link set can0 up && sudo ip link set can1 up

# 4. 使用项目独立测试脚本做 100 帧逐帧一致性与错误计数验收
# 终端 1（接收端）：
python3 Meta/hardware/can_test.py recv --iface can1 --bitrate 500000 --count 100
# 终端 2（发送端）：
python3 Meta/hardware/can_test.py send --iface can0 --bitrate 500000 --count 100

# 5. 查看总线错误状态（ERROR-ACTIVE 正常；若变 ERROR-PASSIVE / BUS-OFF 重点查端接电阻与线序）
ip -details -statistics link show can0 | grep -Ei 'state|berr|restarts|errors'
```

---

## 四、RS485 半双工通信（J22 引脚 5/6，UART1 + `PY.02` 方向控制）

### 4.1 关键原理与踩坑点
- **硬件链路**：CPLD 将 J22 脚 5/6（`RS485_A / B`）路由至 Orin **UART1**（`3100000.serial` → `/dev/ttyTHS1`）；半双工收发方向由模组 **G56 / `PY.02`**（`gpiochip0` line **124**）控制：
  - **发送态**：将 `PY.02` 置**高电平**（`1`）；
  - **接收态**：将 `PY.02` 释放为**高阻输入**，由板上 R358 的 10 kΩ 下拉电阻可靠拉低至接收态（早期 `PY.02` 默认恒高导致只能发不能收）。
- **两大常见坑**：
  1. **主机 FTDI 转换器被 `brltty` 抢占**：Ubuntu 主机插上 `0403:6001` USB-RS485 转换器后 `/dev/ttyUSB0` 秒消失，是盲文终端守护服务 `brltty` 抢走了设备，临时 `mask` 后拔插即可恢复。
  2. **A/B 反接与未共地**：A/B 极性接反会稳定收到规律乱码；必须接信号地并核对 A/B 极性。

### 4.2 RS485 调试与往返验证命令
```bash
# [主机] 若 FTDI 串口消失，检查日志并临时屏蔽 brltty
journalctl -k -b | grep -Ei 'FTDI|brltty|ttyUSB'
sudo systemctl mask --runtime --now brltty-udev.service
ls -l /dev/serial/by-id/

# [Orin 板端] 先启动接收/回发端（出现 READY 后再启动主机端）
sudo python3 Meta/hardware/rs485_test.py orin \
    --port /dev/ttyTHS1 --gpio-chip gpiochip0 --gpio-line 124 --timeout 30

# [主机端] 发起 9600 8N1 24 字节双向往返校验（两端均打印 PASS 即通过）
sudo python3 Meta/hardware/rs485_test.py pc \
    --port /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_*-if00-port0

# [Orin 板端] 检查 UART1 帧错误/校验错误/溢出计数（增量应全为 0）
cat /proc/tty/driver/serial 2>/dev/null || cat /sys/class/tty/ttyTHS1/uartclk
```

---

## 五、HDMI 显示与 USB 拓扑排查

### 5.1 HDMI 显示关键知识
- **原生映射与硬件反接**：AGX Orin 原生 HDMI 通道映射为 **`TX0 = D2`、`TX2 = D0`**（非直觉顺排）；初期无显示通过串口确认系统已到登录态、`GPIO20`（`PA.03`）低有效已拉低、DCB（Display Configuration Block）表头正确，最终锁定硬件数据通道反接，改线后立即恢复显示。
- **常用诊断命令**：
```bash
# 1. 运行已部署进 rootfs 的 Meta 只读显示诊断脚本
sudo /usr/local/sbin/meta-display-diag

# 2. 检查 DRM 显示接口连接态、分辨率与 EDID
for p in /sys/class/drm/card*-*; do
    [ -f "$p/status" ] && echo "$(basename "$p"): $(cat "$p/status")"
done
sudo dmesg | grep -Ei 'tegradisplay|nvidia-drm|hdmi|edid'

# 3. 检查 HDMI 使能脚 GPIO20 (PA.03) 状态（低有效）
sudo grep -F 'PA.03' /sys/kernel/debug/gpio
```

### 5.2 USB 拓扑与更新口 `usb-role-switch`
- **关键修复**：Orin 更新口 `usb2-0` 工作在 `peripheral`（USB Device Mode，提供 `l4tbr0` `192.168.55.1` 管理网口与刷机通路）时，R39.2 驱动要求节点显式声明 `usb-role-switch` 与 `role-switch-default-mode = "peripheral"`，补齐 `jp7-meta-usb-role.patch` 后彻底消除 XUSB 初始化报错。
- **常用核验命令**：
```bash
# 1. 树状查看全部 USB 控制器、Hub 及各设备协商速率（480M = USB2，5000M = USB3.0，10000M = USB3.1）
lsusb -t

# 2. 检查 USB Device Mode 虚拟网口 l4tbr0 与角色切换状态
ip -br addr show l4tbr0
cat /sys/class/usb_role/*/role 2>/dev/null
sudo dmesg | grep -Ei 'tegra-xusb|tegra-xudc|usb-role'
```
