# 专题四：双风扇散热温控、`nvfancontrol` 与 CPLD GPIO15 接管学习指南

本文档面向 **Meta Jetson AGX Orin（32GB / 64GB，JetPack 7.2.1 / `META_VERSION=0.2`）**，系统整理载板双风扇硬件与 CPLD 链路、Linux Thermal/PWM/TACH 专业术语、高 PWM 回落与 22 秒启停两大故障根因、放弃自研 PID 选用官方 `nvfancontrol` V1 曲线的工程决策、GPIO15（`PAC.00`）双阶段接管机制及详注调试命令。

---

## 一、Meta 双风扇与 CPLD 硬件控制架构

```text
                        +-------------------------------------------+
  Orin SoC              |               Meta 载板 CPLD               |       J21 双风扇 (SUNON 4028)
                        |                                           |       额定 26,000 RPM, PPR = 2
  PWM3 (pwm-fan) ------>|  MUX 选路：                                |-----> 风扇1 + 风扇2 PWM (22~28 kHz)
                        |   • GPIO15 = 高 → CPLD 输出 10% PWM 兜底   |
  ORIN_GPIO_15 -------->|   • GPIO15 = 低 → 切交 Orin PWM 控速       |
  (模组 F10 / PAC.00    |   (CPLD 引脚 K11: ORIN_PLD_GPIO_15)       |
   gpiochip0 line 138)  |                                           |
                        |                                           |
  TACH0 (E54 / PQ.02) <-|  测速转发（专用测速控制器 pwm_tach -> RPM） |<----- 风扇1 FG 脉冲（用于 RPM 监控）
  TACH1 (A54 / PP.04) <-|  测速转发（普通 GPIO 输入 -> 跳变判转）     |<----- 风扇2 FG 脉冲（用于判是否在转）
                        +-------------------------------------------+
```

> **引脚更正备忘**：按 `meta_agx_1209.pdf` 与 Orin 引脚表确认，`ORIN_GPIO_15` 对应模组 **F10 / SoC `PAC.00`**（`spi5_sck_pac0`），在 32GB 实机上 `gpiofind PAC.00` 为 **`gpiochip0 138`**（全局 `gpio-650`），切勿与早期误记的 `PG.02` 混淆。

---

## 二、核心专业术语百科

| 术语 | 全称 / 含义 | 在 Meta 散热系统中的具体作用与细节 |
| --- | --- | --- |
| **Thermal Zone (`tj-thermal`)** | Linux 温区抽象（芯片最高结温） | 位于 `/sys/class/thermal/thermal_zone*/`，`tj-thermal` 聚合各传感器最大值（单位毫摄氏度 m℃，如 `43000` = `43.0℃`）。 |
| **Governor (`step_wise` vs `user_space`)** | 温区调速策略治理器 | `step_wise` 由**内核**按设备树 `cooling-levels` 自动管风扇；`user_space` 将控制权移交给**用户态**（如 `nvfancontrol` 或手动调试）。**两者绝不可同时争抢写 PWM**。 |
| **`pwm-fan` & `cooling-levels`** | 内核风扇驱动与离散冷却档位 | 节点位于 `/sys/class/hwmon/hwmon*/pwm1`（0~255）。设备树默认 `cooling-levels = <66 215 255>`（对应 state 0/1/2），写 `215~255` 会改写驱动内部冷却态。 |
| **`tracefs` (`thermal:cdev_update`)** | 内核事件跟踪框架 | 用于精确抓包证明“是谁在何时改写了 PWM”，无需盲猜硬件或软件故障。 |
| **FG & PPR** | Frequency Generator（转速反馈脉冲）/ Pulses Per Revolution | 风扇每转一圈输出的方波脉冲数。SUNON `VF40281BX-Q204-S9H` 实测与规格书均为 **PPR = 2**（`RPM = 频率 × 60 / PPR`）。 |
| **`nvfancontrol`** | NVIDIA 官方用户态温控守护进程 | 读取 `/etc/nvfancontrol.conf`，启动时自动切 `tj-thermal` 为 `user_space`，退出时自动恢复 `step_wise`。支持 `cont`（连续曲线插值）/ `pid`（阶梯步进）和 `open_loop`（按 PWM 查表）/ `close_loop`（按 RPM 闭环）。 |
| **TMARGIN (`GROUP_MAX_TEMP=105`)** | 温度余量模式 | `nvfancontrol` verbose 日志中的 `avgTemp` 在此模式下代表 **`105℃ - Tj` 的余量**，不可直接当成当前芯片物理温度。 |
| **`systemctl freeze` / `thaw`** | systemd cgroup 进程冻结/解冻 | 暂停 `nvfancontrol` 写 PWM 的同时**不触发 `BindsTo` 停止 `meta-fan-handoff`**，是测试接管后手动 PWM 阶跃响应的绝佳手段。 |
| **OC（Over-Current）计数** | 模组过流限频事件计数 | 散热与满载拷机时必须同步监控的指标，正常满载全程应保持 `OC = 0`。 |

---

## 三、开发全过程三大核心排查与架构取舍

### 1. 为什么停掉 `nvfancontrol` 后手动写 PWM 215/255，几秒就掉回 66？
- **根因定位**：`nvfancontrol` 停止时会自动把 `tj-thermal` 的 governor 恢复为内核 `step_wise`。查阅 `drivers/hwmon/pwm-fan.c` 发现：手写 `215~254` 会把冷却状态置为 `state1`，写 `255` 置为 `state2`；随后内核 `kworker` 巡检发现当前 `Tj ≈ 52℃` 远低于 `75℃/95℃` 触发点，在 **0.78~3.94 秒内**通过 `thermal:cdev_update` 事件把冷却状态逐级降回 `state0`（`PWM=66`）。
- **结论**：纯属内核温控正常行为，不是硬件掉 PWM。手动调试 PWM 前，必须先将 `tj-thermal/policy` 切为 `user_space`（且仅允许单一程序写 PWM）。

### 2. 为什么默认 `nvfancontrol` 每 22 秒停转一次（启停循环）？
- **根因定位**：核对 22 页风扇规格书（SUNON `VF40281BX-Q204-S9H`）：额定 **26,000 RPM**、50% PWM 约 **13,000 RPM**、最低 10% 工作点即 **2,600 RPM**。而 NVIDIA 默认配置针对开发套件低速风扇，设定闭环目标仅 **750~2,900 RPM**。闭环控制器发现实测转速远超目标，就把 PWM 一路压到 `64→16→6→3→2→1` 导致风扇停转，停转后再触发 `KICKSTART_PWM=64` 助转，形成 22 秒死循环。

### 3. 为什么最终放弃自研增量 PID，选择官方 `nvfancontrol`（V1 开环曲线）？
我们在 12 月 1 日其实已完整实现自研增量温度 PID 并跑通 31 项在线工况（51℃ 540 s 平均绝对误差 `0.149℃`），但最终仍回归官方原生框架，原因有四：
1. **规避硬件测速尖峰**：实机中稳定 `PWM=66`（~6,500 RPM）时，`TACH0` 会偶发单点 **2 倍尖峰（~13,038~20,899 RPM）**，且 `PWM=0→RPM=0` 滞后约 16 秒。`nvfancontrol` 的 **`open_loop` 直接按 `Tj` 温度插值输出 PWM，不依赖 RPM 反馈**，天然免疫测速尖峰干扰。
2. **原生协同、零维护负担**：官方服务天然管理 `user_space / step_wise` 交接与 BPMP 保护，无需长期屏蔽官方服务防双控抢占，产品化只需维护一份 `.conf` 曲线文件。
3. **实测散热余量充足、调优更直观**：64GB 整机满载 300 s 在最低档 `PWM=66` 下最高 `Tj` 仅 43~55℃；连续插值曲线（`≤55℃→66`，`65→96`，`75→128`，`85→160`，`90→180`，`95→196`，`99→204`，`100℃→255`）无超调/震荡风险，散热工程师直接调拐点即可定型。
4. **留有退路**：自研 PID 代码与证据完整归档，若高温箱测试中确需严格“85℃ 恒温增量 PID”，可随时切换对比。

### 4. 双阶段安全接管机制（`META_VERSION=0.2`）
- **阶段一（开机进 Linux 前）**：MB1 补丁 `jp7-meta-fan-gpio.patch` 将 `PAC.00` 初始化为**输出高** → CPLD 输出默认 **10% PWM** 兜底，防止进系统前或系统挂死时风扇停转。
- **阶段二（Linux 接管后）**：`meta-fan-handoff.service` 通过 `nvfancontrol.service.wants/` 拉起，并以 `After` / `BindsTo` / `PartOf` 与 `nvfancontrol` 强绑定；脚本最多等待 30 秒，确认 `tj-thermal` 已切 `user_space` 且 `pwmfan` PWM > 0 后，用 `gpioset --mode=signal` 持续保持 `PAC.00` 为**输出低**，平滑移交 Orin 控速；服务停止时 `ExecStopPost` 写高交回 CPLD。

---

## 四、详注测试与调试命令清单

### 4.1 刷机后一键核对配置、服务与 GPIO15 接管状态
```bash
# 1. 核对镜像版本、配置文件软链接与服务状态
grep '^META_VERSION=' /etc/os-release
readlink -f /etc/nvfancontrol.conf
systemctl is-enabled nvfancontrol.service
systemctl is-active nvfancontrol.service meta-fan-handoff.service

# 2. 查询当前运行的模式（预期：cool / cont / open_loop）与接管日志
sudo nvfancontrol -q
journalctl -b -u nvfancontrol.service -u meta-fan-handoff.service --no-pager

# 3. 只读查看 GPIO15 (PAC.00) 实时方向与电平（注意：不要用 gpioget，它会把脚切成输入！）
gpiofind PAC.00                                 # 32GB 实测输出：gpiochip0 138
sudo grep -F 'PAC.00' /sys/kernel/debug/gpio    # 接管成功应显示：out lo
```

### 4.2 实时读取芯片温度 `Tj`、当前 PWM 与风扇转速 RPM
```bash
# 动态定位 tj-thermal、pwmfan 与 pwm_tach 节点并打印当前值
for p in /sys/class/thermal/thermal_zone*; do
    [ "$(cat "$p/type")" = "tj-thermal" ] && echo "Tj=$(cat "$p/temp") mC  policy=$(cat "$p/policy")"
done
for h in /sys/class/hwmon/hwmon*; do
    case "$(cat "$h/name")" in
        pwmfan)   echo "PWM=$(cat "$h/pwm1") (0..255)" ;;
        pwm_tach) echo "TACH0_RPM=$(cat "$h/rpm")" ;;
    esac
done
```

### 4.3 接管状态下验证 PWM 阶跃调速（使用 `systemctl freeze`，不触发 CPLD 退回）
```bash
# 冻结 nvfancontrol（保持 PAC.00=out lo 不变），临时将 PWM 升至 160 观察转速，结束自动恢复
sudo bash <<'BASH'
set -euo pipefail
for h in /sys/class/hwmon/hwmon*; do
    case "$(cat "$h/name")" in
        pwmfan)   pwm="$h/pwm1" ;;
        pwm_tach) rpm="$h/rpm" ;;
    esac
done
orig=$(cat "$pwm")
restore() { printf '%s\n' "$orig" > "$pwm" || true; systemctl thaw nvfancontrol.service; }
trap restore EXIT

systemctl freeze nvfancontrol.service
echo "Before: PWM=$(cat "$pwm") RPM=$(cat "$rpm")"
echo 160 > "$pwm"
for i in 1 2 3 4; do sleep 3; echo "Step160 #$i: PWM=$(cat "$pwm") RPM=$(cat "$rpm")"; done
printf '%s\n' "$orig" > "$pwm"
for i in 1 2 3; do sleep 3; echo "Restore #$i: PWM=$(cat "$pwm") RPM=$(cat "$rpm")"; done
BASH
# 实测 32GB (v0.2)：PWM 75 -> 160 -> 75 对应 RPM 7,373 -> 16,362/16,398 -> 7,402
```

### 4.4 手动切换 GPIO15 验证 CPLD 10% 兜底与 Orin 接管
```bash
# 先停接管服务释放 GPIO15（保持 nvfancontrol 运行）
sudo systemctl stop meta-fan-handoff.service

# 拉高 -> 切给 CPLD 输出 10% 默认 PWM（按 Ctrl+C 退出）
sudo gpioset --mode=signal gpiochip0 138=1

# 拉低 -> 切回 Orin PWM 控制（按 Ctrl+C 退出）
sudo gpioset --mode=signal gpiochip0 138=0

# 测完恢复自动接管
sudo systemctl start meta-fan-handoff.service
sudo grep -F 'PAC.00' /sys/kernel/debug/gpio
```

### 4.5 暂停自动调速做纯手动 PWM 调试（兼容无接管镜像）
```bash
tj=$(grep -lx 'tj-thermal' /sys/class/thermal/thermal_zone*/type); tj_dir="${tj%/type}"
sudo systemctl stop nvfancontrol
echo user_space | sudo tee "$tj_dir/policy"   # 关键：切 user_space 防止内核 step_wise 回写！

# 写入目标 PWM（0..255），注意持续监控温度
echo 128 | sudo tee /sys/class/hwmon/hwmon*/pwm1   # 实际操作请替换为 pwmfan 对应路径

# 测试结束务必恢复自动温控！
sudo systemctl start nvfancontrol
```

### 4.6 使用 `tracefs` 抓包定位“是谁改了 PWM”（经典内核排障技巧）
```bash
# 创建独立 tracefs 实例，仅监控 thermal:cdev_update 且过滤 pwm-fan，不干扰系统主 trace
sudo mkdir -p /sys/kernel/tracing/instances/fan_dbg
echo 'type == "pwm-fan"' | sudo tee /sys/kernel/tracing/instances/fan_dbg/events/thermal/cdev_update/filter
echo 1 | sudo tee /sys/kernel/tracing/instances/fan_dbg/events/thermal/cdev_update/enable
echo 1 | sudo tee /sys/kernel/tracing/instances/fan_dbg/tracing_on
# ... 复现 PWM 跳变后读取记录 ...
sudo cat /sys/kernel/tracing/instances/fan_dbg/trace
# 用完清理：
echo 0 | sudo tee /sys/kernel/tracing/instances/fan_dbg/tracing_on
sudo rmdir /sys/kernel/tracing/instances/fan_dbg
```

### 4.7 散热离线测试包常用命令（`Meta/nvfancontrol/thermal_test`）
```bash
# 1. 刷机后静态与接管状态自检（只读，不改控）
sudo python3 meta_fan_test.py --check

# 2. 运行 7 阶段自动工况矩阵（空闲 / CPU / GPU / 联合负载 / 冷却，含 CSV 与 tegrastats 归档）
sudo python3 meta_fan_matrix.py --output-dir ./fan_run_01
```
