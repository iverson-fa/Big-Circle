# 专题二：GMSL2 8 路相机链路、PoC 供电与三模式硬同步学习指南

本文档面向 **Meta Jetson AGX Orin（JetPack 7.2.1 / L4T R39.2.1 / Linux 6.8.12-tegra）+ MAX9296A + MAX9295A + 森云 AR0233C** 相机链路，系统整理 GMSL 从硬件物理层到 Linux V4L2 应用层的完整工作过程、核心术语、首帧短帧（`CHANSEL_SHORT_FRAME`）根因与驱动内解决方案、板端 `sync_mode` 三种同步模式原理（含 MAX9296A 片上 30 Hz FSYNC 硬同步与外部触发转发）以及常用板端调试命令。

---

## 一、GMSL 相机采集全景链路

一条完整的车载 GMSL2 摄像头视频流，需要经过 **传感器/ISP → 串行器 → 同轴线缆（含 PoC 供电）→ 解串器 → MIPI CSI-2 → Orin NVCSI/VI 硬件 → RCE 固件 → Linux V4L2** 多个环节：

```text
+--------------------+     MIPI CSI-2     +--------------------+
| 相机模组 (AR0233C)  | -----------------> | 串行器 MAX9295A     |
| Sensor + 内置 ISP   |  1080p30 UYVY      | 默认 I2C: 0x40     |
| 默认 I2C: 0x1a      |  MFP7 (0x02d3)     | 别名: 0x60 / 0x62  |
+--------------------+                    +---------+----------+
                                                    |
                             单根同轴电缆 (GMSL2 高速视频 + 双向 I2C + PoC 供电)
                             PoC 由载板 i2c-0 上 MAX20087 (0x28 / 0x29) 供电
                                                    |
                                          +---------v----------+
                                          | 解串器 MAX9296A     |
                                          | (J15 Port1/2: U20) |
                                          | 载板 i2c-2: 0x68   |
                                          | Pipe Y(A) + Z(B)   |
                                          +---------+----------+
                                                    |
                                     MIPI CSI-2 D-PHY (4-lane, 1.2 Gbps/lane)
                                     VC0 (Link A / CH5) + VC1 (Link B / CH6)
                                                    |
       =============================================v=============================================
       Jetson AGX Orin SoC
       +------------------------+    +------------------------+    +-----------------------------+
       | NVCSI / CIL (PORT E)   | -> | VI5 (Video Input 引擎)  | -> | DMA 写入 DDR 内存            |
       | 物理层解包、字节对齐     |    | 按 VC 过滤、校验行数     |    | 通知 RCE (RTCPU) 实时核      |
       +------------------------+    +------------------------+    +--------------+--------------+
                                                                                  |
       Linux 内核 & 用户态                                                         v
       +------------------------+    +------------------------+    +-----------------------------+
       | meta_ar0233c.ko 驱动    |    | tegra-capture-vi / MC  | <- | capture-ivc / rtcpu trace   |
       | 控制 I2C SerDes & 时序  |    | /dev/media0            |    | /dev/video0, /dev/video1    |
       +------------------------+    +------------------------+    +--------------+--------------+
                                                                                  |
                                                                                  v
                                                                      v4l2-ctl / 应用程序读取帧
```

### Meta 载板 GMSL 硬件映射速查

载板共用两条摄像头相关 I²C 总线（详见 `hardware/I2C总线映射.md`）：
- **`/dev/i2c-0`（`3160000.i2c`）**：两颗 **MAX20087** PoC 同轴供电管理芯片（7 位地址 `0x28`、`0x29`）。
- **`/dev/i2c-2`（`3180000.i2c`）**：四颗 **MAX9296A** 解串器，每颗负责同连接器内的 2 路同轴（Link A + Link B）：

| 连接器 | 实体端口 | 通道 | MAX9296A（`i2c-2`） | 链路 / 管线 | Orin CSI → VI | VC | PoC（`i2c-0`）与通道 | 固定 `udev` 节点 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **J12** | Port1 | CH1 | U22 (`0x48`) | Link A / Pipe Y | CSI A (`0`) → VI0 (`0`) | VC0 | `0x28` **OUT1** (`0x06`) | `/dev/video-ch1` (`/dev/video-j12-p1`) |
| **J12** | Port2 | CH2 | U22 (`0x48`) | Link B / Pipe Z | CSI A (`0`) → VI0 (`0`) | VC1 | `0x28` **OUT3** (`0x08`) | `/dev/video-ch2` (`/dev/video-j12-p2`) |
| **J12** | Port3 | CH3 | U21 (`0x4a`) | Link A / Pipe Y | CSI C (`2`) → VI1 (`2`) | VC0 | `0x28` **OUT2** (`0x07`) | `/dev/video-ch3` (`/dev/video-j12-p3`) |
| **J12** | Port4 | CH4 | U21 (`0x4a`) | Link B / Pipe Z | CSI C (`2`) → VI1 (`2`) | VC1 | `0x28` **OUT4** (`0x09`) | `/dev/video-ch4` (`/dev/video-j12-p4`) |
| **J15** | Port1 | CH5 | U20 (`0x68`) | Link A / Pipe Y | CSI E (`4`) → VI0 (`4`) | VC0 | `0x29` **OUT1** (`0x06`) | `/dev/video-ch5` (`/dev/video-j15-p1`) |
| **J15** | Port2 | CH6 | U20 (`0x68`) | Link B / Pipe Z | CSI E (`4`) → VI0 (`4`) | VC1 | `0x29` **OUT3** (`0x08`) | `/dev/video-ch6` (`/dev/video-j15-p2`) |
| **J15** | Port3 | CH7 | U19 (`0x6c`) | Link A / Pipe Y | CSI G (`6`) → **VI1 (`5`)** | VC0 | `0x29` **OUT2** (`0x07`) | `/dev/video-ch7` (`/dev/video-j15-p3`) |
| **J15** | Port4 | CH8 | U19 (`0x6c`) | Link B / Pipe Z | CSI G (`6`) → **VI1 (`5`)** | VC1 | `0x29` **OUT4** (`0x09`) | `/dev/video-ch8` (`/dev/video-j15-p4`) |

> **PoC 映射规律**：`0x28` 负责 J12、`0x29` 负责 J15；两颗芯片对称交叉对应：**奇数脚 `OUT1/OUT3` → Port1/Port2**，**偶数脚 `OUT2/OUT4` → Port3/Port4**。接入单颗 AR0233C 正常上电时 ADC 原码约 `0x1e~0x20`（空载 `0x00`），且读取 `0x06~0x09` 必须逐寄存器单读（`r1`）。

---

## 二、核心术语百科

### 2.1 GMSL / SerDes 与供电术语

| 术语 | 全称 / 含义 | 在本系统中的具体作用与细节 |
| --- | --- | --- |
| **GMSL / GMSL2** | Gigabit Multimedia Serial Link（千兆多媒体串行链路） | ADI/Maxim 车载高速串行链路协议，支持在单根同轴电缆上同时传输高速前向视频（3/6 Gbps）、双向控制通道（I²C/GPIO/UART）以及直流供电（PoC）。 |
| **SerDes** | Serializer / Deserializer（串行器 / 解串器） | 相机侧的 **MAX9295A**（串行器，Device ID `0x91`）把相机 MIPI 并行信号转为 GMSL2 串行信号；载板侧的 **MAX9296A**（解串器，Device ID `0x94`）将其还原为 MIPI CSI-2 送入 Orin。 |
| **PoC** | Power over Coax（同轴供电） | 通过同轴线缆给远端摄像头模组提供直流电源。Meta 载板由 `/dev/i2c-0` 上的 MAX20087（`0x28`/`0x29`）负责各路使能、过流保护与电流采样。 |
| **Figure 21 聚合模式** | Independent GMSL2 Links with Aggregated Output | MAX9296A 数据手册第 32 页定义的双路聚合模式：Link A 与 Link B 独立接收两路同轴视频，解串后汇总到同一个 4-lane MIPI CSI-2 输出口（DPHY1 / CSI-A），通过不同的虚拟通道（VC0 / VC1）区分两路图像。 |
| **I²C 别名翻译与远端隔离** | Address Translation & `DIS_REM_CC` | 4 颗 MAX9296A 挂在同一条 `i2c-2` 总线上，且所有远端 MAX9295A 出厂地址都是 `0x40`、ISP 都是 `0x1a`。初始化单个链路时，必须先将其他 3 颗 MAX9296A 的 `REG1 (0x0001)` bit4（`DIS_REM_CC`）置 1 以屏蔽其远端控制通道，再将当前链路的 MAX9295A 改写为唯一别名（如 `0x60`/`0x62`），并通过 `0x0042`/`0x0043` 将 ISP 映射为唯一别名（`0x1b`/`0x1c`）。 |
| **Pipe X / Y / Z / U** | MAX9296A 内部四条视频接收管线 | MAX9296A 内部具备 4 条独立的视频管线。当前 J15 双路聚合中，Link A（CH5）走 **Pipe Y**，Link B（CH6）走 **Pipe Z**。 |
| **`CTRL0 (0x0010)` & `RESET_ONESHOT`** | 链路选择与单次复位位（bit5） | 低 2 位选择激活的 GMSL 链路（`0x01`=Link A、`0x02`=Link B、`0x03`=双链路聚合）；置位 bit5（`0x20`）触发链路重训生效。 |
| **`CTRL3 (0x0013)` & `LOCKED`** | 物理链路锁定状态寄存器 | bit3（`0x08`）为 `LOCKED`。实测单链锁定时常读到 `0xda`（Link A）或 `0xea`（Link B），双链聚合锁定时为 `0xfa`，未锁时为 `0x12`。 |
| **`VID_EN` (`0x0002`)** | Video Pipe Enable（视频管线开关） | bit5=`VID_EN_Y`、bit6=`VID_EN_Z`，控制 MAX9296A 对应视频接收管线是否开启解码。 |
| **`STR_SEL` (`0x0051`/`0x0052`)** | Stream ID Select（流编号匹配） | 指定 Pipe Y / Pipe Z 接收 GMSL2 链路上哪个 Stream ID 的视频包（Link A 设 `0x01`，Link B 设 `0x02`；设为 `0x0f` 可断开该管线流匹配）。 |
| **`CSI_OUT_EN` (`0x0313` bit1)** | MIPI CSI-2 输出总使能 | 控制 MAX9296A 是否向外输出 MIPI CSI-2 数据包。 |
| **`VID_LOCK` (`0x011a`/`0x012c` bit6)** | Video Pipeline Lock（视频管线锁定） | `VIDEO_RX8` 寄存器（Pipe Y 在 `0x011a`，Pipe Z 在 `0x012c`）：bit5 为 `VID_PKT_DET`（检测到视频包），bit6 为 `VID_LOCK`（视频时序已锁定），bit7 为块长错误，bit4 为序列错误。正常出图时读回 `0x62`。 |
| **`MAP_EN_L` / `MAP_SRC` / `MAP_DST` / `MAP_DPHY_DEST`** | MIPI 路由与 VC/DT 重映射寄存器组 | Pipe Y 在 `0x044b~0x046d`，Pipe Z 在 `0x048b~0x04ad`。决定把哪些 Data Type（YUV422 `0x1e`、`FS 0x00`、`FE 0x01`）映射到哪个目标 VC（VC0/VC1）以及输出到哪组 DPHY（`0x15` 表示 3 条映射均输出到 DPHY1）。 |
| **`MFP`（如 `MFP7 0x02d3`）** | Multi-Function Pin（多功能 GPIO 引脚） | MAX9295A / MAX9296A 的通用复用脚，可做普通 GPIO、UART 透传或 FSYNC 触发隧道。在森云 AR0233C 上，MAX9295A 的 `MFP7` 连接相机内部 GW5200 ISP 的同步/触发输入脚：写 `0x10`（常高）进入自由运行；写 `0x00`（拉低）停止出帧；写 `0x84`/`0x04` 配合 `0x02d5=0x07` 进入 GMSL2 反向触发接收模式。 |
| **FSYNC** | Frame Synchronization（帧同步信号） | 周期性脉冲（如 30 Hz，周期 33.333 ms），用于控制多颗摄像头在同一时刻开始曝光/出帧，消除各模组晶振频差导致的相位随机与时间漂移。MAX9296A 内置 FSYNC 发生器（`0x03e0~0x03f1`），也支持接收外部同步脉冲经 `MFP5`/`MFP6` 转发。 |
| **GMSL2 反向 GPIO 隧道** | Reverse-Channel GPIO Tunneling（`TX_ID` / `RX_ID`） | GMSL2 允许将解串器侧的内部 FSYNC 或物理 MFP 电平变化打包进反向控制通道，通过 **GPIO ID（0~31）** 精准路由到远端串行器对应 MFP 脚输出。本驱动中解串器发送 ID 与远端串行器 `MFP7` 接收 ID 均约定为 **`ID = 7`**（`DES 0x03f1=0x38` 或 `0x02c0/0x02c3=0xa7` 对应 `SER 0x02d5=0x07`）。 |

---

### 2.2 MIPI CSI-2 协议与视频帧时序术语

| 术语 | 全称 / 含义 | 说明与实测数值 |
| --- | --- | --- |
| **MIPI CSI-2 / D-PHY** | Camera Serial Interface 2 / 差分物理层 | 摄像头与处理器之间的高速点对点接口。当前配置为 1 对时钟 lane + 4 对数据 lane，物理速率 `1.2 Gbps/lane`（MIPI 时钟 `600 MHz` DDR）。 |
| **VC（`vc_id`）** | Virtual Channel（虚拟通道） | MIPI CSI-2 包头中的 2-bit 字段（取值 `0~3`），用于在同一条 4-lane 物理总线上复用多路摄像头数据流（CH5=`VC0`，CH6=`VC1`）。 |
| **短包（Short Packet）：`FS` / `FE`** | Frame Start (`DT=0x00`) / Frame End (`DT=0x01`) | 长度仅 4 字节的控制包，不含像素，专门用来标定一帧图像的开始和结束。接收端必须先看到 `FS`，再收像素行，最后看到 `FE`。 |
| **长包（Long Packet）与 `DT`** | Data Type（数据类型） | 每一行图像像素打包为一个长包。当前格式为 YUV422 8-bit（`DT=0x1e`），1080p 完整一帧必须包含 1080 个有效像素长包。 |
| **UYVY（YUV422 8-bit）** | 打包像素排列顺序 `[U0 Y0 V0 Y1]` | 每像素平均占 2 字节（16 bit），单帧 `1920×1080` 大小恒为 `1920 × 1080 × 2 = 4,147,200` 字节；30 fps 单路带宽约 `124.4 MB/s`。 |
| **行周期与消隐期（VBP / VFP）** | Vertical Back/Front Porch（垂直后/前沿消隐） | 实测 AR0233C 1080p30 参数：<br>• 帧周期：`33.331 ms`（总计约 1125 行）<br>• 单行时间：`~29.64 µs`<br>• **VBP（`FS → Line 1`）**：`485.8 µs`（约 **16.4 行**）<br>• **有效图像（`Line 1 → Line 1080`）**：`31.977 ms`（**1080 行**）<br>• **VFP（`FE → 下一帧 FS`）**：`867.5 µs`（约 **29.3 行**） |

---

### 2.3 Jetson Orin 采集架构与 RCE / Trace 术语

| 术语 | 全称 / 含义 | 说明 |
| --- | --- | --- |
| **NVCSI** | NVIDIA Camera Serial Interface 控制器 | Orin SoC 内部接收 MIPI 信号的硬件模块，负责按端口（PORT A/C/E/G）与虚拟通道（VC）解包并转发给 VI。 |
| **CIL** | Camera Interface Logic（D-PHY 物理接口逻辑） | NVCSI 内部负责 D-PHY 高速（HS）/低功耗（LP）状态切换、时钟锁定和字节对齐的子模块。`cil_settletime = "0"` 表示由 RCE 按速率自动计算。 |
| **VI / VI5** | Video Input（Orin 为第 5 代 VI 引擎） | 负责把 NVCSI 送来的像素流按分辨率/格式校验，并通过 DMA 写入内存。注意 Orin 的 VI stream 编号只有 `0~5`：物理端口 CSI G（`port-index=6`）在 NVCSI 入口用 `6`，但连到 VI 端必须用 `port-index=5`（否则驱动会因空指针触发 kernel panic）。 |
| **RCE / RTCPU** | Real-Time Camera Engine（实时相机协处理器） | Orin 芯片内一颗独立运行相机固件的 Cortex-R5 实时核，直接管理 NVCSI 与 VI 硬件状态机，并通过 IVC 邮箱与 Linux 内核通信。 |
| **`rtcpu_vinotify_event`** | VI 硬件通知跟踪事件 | 打开 `/sys/kernel/tracing/events/tegra_rtcpu/enable` 后捕获的纳秒级底层事件流，记录了每一帧的 `FS`、`CHANSEL_PXL_SOF`、`CHANSEL_PXL_EOF`、`ATOMP_FRAME_DONE`、`FE` 和异常事件及其硬件时间戳 `vi_tstamp`。 |
| **`CHANSEL_PXL_SOF` / `EOF`** | Channel Selector Pixel Start/End of Frame | VI 通道选择器收到**第 1 行有效像素（SOF）**和**最后 1 行有效像素（EOF）**的精确事件。完整 1080 行的 EOF `data` 中行号为 `0x0437`（0-indexed，即第 1079 行 = 共 1080 行）。 |
| **`CHANSEL_SHORT_FRAME`** | 短帧硬件错误事件 | VI 收到 `FE` 时，发现实收行数少于设定的 1080 行。其 `data` 字段的高 16 位直接记录了实收行数，例如 `0x0437200001000000` 表示实收 `0x0437 = 1079` 行，`0x0407...` 表示实收 `1031` 行。 |
| **`ATOMP_FRAME_DONE`** | Atom Packer Frame Done | VI 打包器（Atom Packer）将一整帧像素完整写入内存的完成事件；有它才代表这一帧健康交付给了 V4L2。 |
| **`corr_err` / `err_data 131072`** | Correctable Error（可恢复错误） | 内核 `tegra-camrtc-capture-vi` 收到短帧告警后打印的日志：`131072 = 0x20000 = BIT(17)` 即短帧标志位。驱动会自动丢弃残帧并等待下一帧，不阻塞采集，但会丢 1 帧并输出错误日志。 |
| **`uncorr_err`** | Uncorrectable Error（不可恢复错误） | 如 `request timed out after 2500 ms`，表示在 2.5 秒内完全没有收到有效帧（链路未锁、VC/路由不匹配或无时钟输入）。 |

---

### 2.4 Linux V4L2 与 Tegra 相机驱动术语

| 术语 | 含义 | 说明 |
| --- | --- | --- |
| **Media Controller (`/dev/media0`)** | 媒体拓扑管理框架 | 用图（Entity + Pad + Link）把 `meta_ar0233c (subdev) → NVCSI (subdev) → vi-output (/dev/videoX)` 串联起来，可用 `media-ctl -p` 查看。 |
| **`v4l2_subdev`** | V4L2 子设备抽象 | 相机驱动（`meta_ar0233c.ko`）在内核中注册为 `v4l2_subdev`，向上提供 `s_power`（上电/下电）、`s_stream`（启流/停流）、`get_fmt`（格式查询）等回调。 |
| **DTB / Overlay / `extlinux.conf`** | 设备树与启动项配置 | 相机 I²C 节点、NVCSI 通道与 VI 端口拓扑写在 `meta-ar0233c-dual-overlay.dts`，通过 `fdtoverlay` 合入基础 DTB，再在 `/boot/extlinux/extlinux.conf` 中通过 `FDT` 指定测试启动项加载。 |
| **`open()` → `s_power(1)`** | 设备打开阶段的上电回调 | 应用调用 `open("/dev/video0")` 时触发 `vi5_power_on() → tegra_channel_set_power(1) → s_power(1)`。此时 **NVCSI 与 VI 尚未开始收图**。 |
| **`VIDIOC_STREAMON` → `s_stream(1)`** | 正式开始采集的启流回调 | 在 Tegra VI5 框架中（见 `vi5_fops.c`），`STREAMON` 会**先完成 `vi5_channel_open`、`tegra_channel_capture_setup` 和采集请求入队，最后才调 `s_stream(1)`**。 |

---

## 三、GMSL 链路从上电到出图的完整过程

结合当前驱动 `camera/ar0233c/meta_ar0233c.c` 和设备树 `camera/ar0233c/meta-ar0233c-dual-overlay.dts`，整个运行流程可分为 4 个阶段：

### 阶段 1：上电、驱动探测（Probe）与拓扑绑定
1. 载板上电后，MAX20087（`i2c-0` `0x28`/`0x29`）默认开启四路 PoC 给同轴口供电，相机模组与 MAX9295A 上电启动。
2. 内核加载 `meta_ar0233c.ko`，按设备树依次 probe `2-001b`（U20 `0x68` Link A，串行器别名 `0x60`）与 `2-001c`（U20 `0x68` Link B，串行器别名 `0x62`）：
   - 读取 U20 `0x000d` 确认 Device ID 为 `0x94`；
   - 两路共享同一个 `struct meta_deserializer` 组对象；
   - 向 `tegracam` 与 `v4l2_async` 注册子设备，与 NVCSI、VI 绑定生成 `/dev/video0` 和 `/dev/video1`。

### 阶段 2：GMSL2 物理建链与 I²C 别名分配（`prepare_links`）
1. 逐一处理同组内的 Link A、Link B（`setup_link`）：
   - **屏蔽干扰**：把 `i2c-2` 上其余 3 颗 MAX9296A（`0x48`/`0x4a`/`0x6c`）的 `REG1 (0x0001)` bit4 `DIS_REM_CC` 置 1，只保留当前目标 U20 `0x68` 的远端控制通道打开。
   - **单链锁链（`lock_link`）**：向 U20 `CTRL0 (0x0010)` 写 `0x01 | 0x20`（Link A）或 `0x02 | 0x20`（Link B），轮询 `CTRL3 (0x0013)` 直到 bit3 `LOCKED = 1`。
   - **串行器改别名（`serializer_control`）**：读取远端 `0x40` 的 Device ID 确认是 MAX9295A（`0x91`），写寄存器 `0x0000` 将其 7 位地址改写为 `0x60`（Link A）或 `0x62`（Link B）；配置 `0x0010`、`0x0042`/`0x0043`（将远端 ISP `0x1a` 映射为 `0x1b`/`0x1c`）以及 MFP0/跨时钟引脚。
   - **恢复控制通道**：恢复其他 3 颗 MAX9296A 的 `REG1`。
2. **切换双链聚合**：向 U20 `CTRL0 (0x0010)` 写入 `(links | 0x20)`（两路均就绪时为 `0x03 | 0x20`），等待 `120 ms`，U20 进入 Link A + Link B 同时锁定态（`CTRL3 = 0xfa`）。

### 阶段 3：视频管线与虚拟通道映射配置
1. **解串器公共 MIPI TX 配置（`deserializer_video`）**：
   - `0x0330=0x04`、`0x0333=0x4e`、`0x0334=0xe4`、`0x0332=0xf0`、`0x044a=0xc0`（4-lane）、`0x0320=0x2c`（1.2 Gbps）。
2. **串行器与解串器各通道映射**：
   - **Link A（CH5 → Pipe Y → VC0）**：MAX9295A `0x60` 接收相机 4-lane MIPI YUV422 并打成 Stream ID 1；MAX9296A Pipe Y 绑定 `0x0051=0x01`，在 `0x044b~0x046d` 将 YUV422(`0x1e`)、`FS(0x00)`、`FE(0x01)` 保持 VC0 并路由到 DPHY1（`0x046d=0x15`）。
   - **Link B（CH6 → Pipe Z → VC1）**：MAX9295A `0x62` 打包为 Stream ID 2；MAX9296A Pipe Z 绑定 `0x0052=0x02`，在 `0x048b~0x04ad` 将 YUV422(`0x1e→0x5e`)、`FS(0x00→0x40)`、`FE(0x01→0x41)` 的高两位重映射为 **VC1**，同样输出到 DPHY1（`0x04ad=0x15`）。
3. **启动视频与输出**：拉高 MAX9295A `MFP7`（`0x02d3=0x10`），开启 MAX9296A `VID_EN_Y/Z`（`0x0002`）与 `CSI_OUT_EN`（`0x0313` bit1）。约 `35~48 ms` 后，`0x011a`/`0x012c` 的 `VID_LOCK` 置 1（读值 `0x62`）。

### 阶段 4：V4L2 采集生命周期
1. `open("/dev/videoX")` → 调用 `s_power(1)`。
2. `VIDIOC_S_FMT`（`1920×1080 UYVY`）→ `VIDIOC_REQBUFS`（申请 MMAP DMA 缓存）→ `VIDIOC_QBUF`（入队空缓存）。
3. `VIDIOC_STREAMON` → VI5 打开通道、配置 NVCSI（PORT E / 4-lane / 600 MHz / VC0 或 VC1）、向 RCE 下发采集请求 → 调用 `s_stream(1)`。
4. 每收到一帧完整 `FS → 1080 行 → FE`，VI 触发 `ATOMP_FRAME_DONE`，内核唤醒用户态 `VIDIOC_DQBUF` 取走 4,147,200 字节图像数据。
5. `VIDIOC_STREAMOFF` → `s_stream(0)` → `close()` → `s_power(0)`。

---

## 四、经典故障剖析：开流首帧短帧（`CHANSEL_SHORT_FRAME`）根因与解决

### 4.1 故障现象与关键数据
在原始驱动下，无论是单路还是双路开流，每次 `STREAMON` 的第 1 帧都会被 VI 丢弃，内核打印 `corr_err: discarding frame 1, flags: 0, err_data 131072`。在 2026-12-19 的 20 轮自动化 `rtcpu` trace 统计中，发现极强规律：
- 首次冷启动第 1 轮（Cycle 0）：固定收到 **1031 行**（`0x0407`），`FS1 → FS2 = 31.423 ms`。
- 后续所有轮次（Cycle 1..9，两路共计 19/19 轮）：**100% 固定收到 1079 行**（`0x0437`），且：
  - `FS → SOF` = **`29.6 µs`（1.0 行）**，正常帧为 **`485.8 µs`（16.4 行）**；
  - `FS1 → FS2` = **`32.845 ms`**，正常帧周期为 **`33.331 ms`**；
  - 差值 `33.331 - 32.845 = 0.486 ms = 486 µs` —— **与正常 `FS → Line 1` 消隐期分毫不差**！

```text
正常帧:  [FS] --- 486 µs (16.4行) --- [Line 1 (SOF)] ... 1080行 ... [Line 1080] [FE] --- 867 µs --- [下一帧 FS]
短帧:    (无FS)                        [Line 1 被合成FS] [Line 2 (SOF)] ... 1079行 ... [FE] --- 867 µs --- [下一帧 FS]
                                      |<-- 29.6 µs (1行) -->|
```

### 4.2 三层叠加根因
1. **MAX9296A 解串器侧**：每次开启一条视频管线（无论通过 `VID_EN`、`STR_SEL` 还是 `CSI_OUT_EN`），MAX9296A 从未锁定进入 `VID_LOCK=1` 时，会消费掉首帧的同步边沿而**不向 MIPI 总线发出该帧的 `FS` 短包**，直接从像素行开始发送。
2. **Orin NVCSI/VI 侧**：VI 在未见到 `FS` 的情况下先收到 `Line 1` 像素长包，硬件会在 `Line 1` 处补发内部 `FS`（吞掉 `Line 1`），把 `Line 2` 当作 `CHANSEL_PXL_SOF`，收至 `Line 1080` 后遇到 `FE`，实收 1079 行（少 1 行），判定 `CHANSEL_SHORT_FRAME` 并丢弃。
3. **VI5 驱动调用顺序**：Tegra VI5 在 `VIDIOC_STREAMON` 中**先让 VI 排队收图，再调传感器 `s_stream(1)`**；原驱动把开管线放在 `s_stream(1)`，因此 VI 每次必定撞上 MAX9296A 的首帧缺 `FS` 过渡帧。

### 4.3 对照实验与驱动内根治方案
通过 8 组模块化实验逐一排除了“MFP7 触发顺序”“D-PHY 时钟首次唤醒”等干扰假设，并证实：**只要 MAX9296A 已经在稳态持续推流（带完整 `FS`/`FE`），Tegra NVCSI/VI 在任意随机时刻开启采集，都会自动忽略半帧并精确等到下一个真实 `FS`，首帧即完整 1080 行。**

最终方案已**直接合入官方内核驱动** `camera/ar0233c/meta_ar0233c.c`（`group_video_start` / `group_video_stop`），并在单路各 10 轮循环、双路并发压力、30 秒 900 帧持续流及 `sync_mode=1` 10 轮硬同步冷启中均验证 `CHANSEL_SHORT_FRAME = 0`、`dmesg` 报错 `0`：
- 将共享解串器 U20 的链路建立、视频管线开启和 `CSI_OUT_EN` 前移到 **`ar0233c_power_on`（`open()` 阶段，早于 VI 采集排队）**；
- 轮询等待已建链管线 `VID_LOCK = 1`，随后留出排空窗口（`sync_mode=0` 为 **`50 ms`**，`sync_mode=1` 因锁相需要更长稳定期为 **`160 ms`**）跳过过渡帧；
- 用共享引用计数 `power_users` 管理 U20，双路各自开停互不干扰，全部关闭后才统一关闭 FSYNC、`CSI_OUT_EN` 与视频管线。

### 4.4 驱动内解决 vs 诊断脚本（`firstframe_cycles.py`）的分工
很容易把内核修复和仓库里的测试脚本混淆，两者职责完全独立：
- **短帧问题由驱动本身完全解决**：用户态正常调用 `v4l2-ctl`、GStreamer、OpenCV 或自研 V4L2 程序采帧时，**不需要运行任何辅助脚本**。
- **`camera/ar0233c/tools/firstframe_cycles.py` 是自动化验收/诊断工具**：它不参与正常采集或同步控制，仅用于回归测试——通过循环 N 次启动和关闭 `v4l2-ctl`，同时打开内核 `tegra_rtcpu` trace 与统计 `dmesg`，自动解析每轮第 1 帧到底是健康完整帧（`ATOMP_FRAME_DONE`）还是短帧（`CHANSEL_SHORT_FRAME` 及实收行数），以此量化验证驱动修改是否彻底消除了首帧短帧。

---

## 五、帧同步原理与板端 `sync_mode` 深度解析

### 5.1 什么是 FSYNC，为什么需要硬同步（Free-run vs FSYNC）
**FSYNC**（Frame Synchronization，帧同步）本质上是一个**周期性的硬件触发脉冲信号**（如 30 fps 对应 30 Hz、周期 `33.333 ms`），作用类似统一发令枪：让多颗相机在同一个脉冲边沿**同时开始曝光并输出一帧**。

AR0233C 模组内部集成了 GW5200 ISP，支持**自由运行（Free-run）**和**脉冲触发同步（FSYNC）**两种出帧机制，均由串行器 MAX9295A 的 **`MFP7`** 引脚控制：

- **自由运行（Free-run）**：两颗相机各自依赖板载晶振以名义 30 fps 自主出帧。两个问题无法靠软件事后消除：
  1. **初始相位随机**：两路开流后帧时间差可能是 `0 ~ 33.3 ms` 之间的任意值（例如实测曾为 `12.0 ms` 或 `19.5 ms`），对于高速运动目标会造成严重画面错位。
  2. **长期晶振漂移**：两颗晶振存在数 ppm 频差，实测自由运行 5 秒内帧差即从 `12.007 ms` 漂移到 `12.020 ms`（`+13 µs`），长时间运行会持续累积漂移，甚至出现一帧跳变。
- **硬件帧同步（FSYNC）**：由**同一个主时钟源**发出统一的 30 Hz 脉冲，经 GMSL2 反向通道同时送到两颗相机的 `MFP7`。两颗相机在同一个脉冲边沿同步曝光并出帧，从物理上锁死相位且**零累积漂移**（实测帧差稳定在 `< 1 行` = `29.6 µs` 内）。

```text
                        +---------------------------------------------+
                        |        MAX9296A 解串器 (U20, 0x68)           |
 外部同步源 (mode 2)     |  [内部 25MHz 晶振 30Hz FSYNC] (mode 1)       |
 Orin GPIO18 -> Q87 ->  |     0x03e5~0x03e7 = 0x0CB735 (30Hz)         |
 CPLD -> MFP5 / MFP6 -->|     0x03f1 = 0x38 (TX_ID = 7)               |
 (0x02bf~0x02c3, ID=7)  +---------------+-------------+---------------+
                                        |             |
                        GMSL2 反向通道   | (TX_ID=7)   | (TX_ID=7)
                        同轴电缆         v             v
                          +-----------------+     +-----------------+
                          | MAX9295A (0x60) |     | MAX9295A (0x62) |
                          | Link A (CH5)    |     | Link B (CH6)    |
                          | MFP7 (RX_ID=7)  |     | MFP7 (RX_ID=7)  |
                          +--------+--------+     +--------+--------+
                                   |                       |
                                   v                       v
                          AR0233C / GW5200 #1     AR0233C / GW5200 #2
                          (同步曝光 -> VC0)        (同步曝光 -> VC1)
```

### 5.2 GMSL2 反向通道是 I²C 控制链路吗？
**不是等同关系——I²C 只是 GMSL2 反向通道承载的多种虚拟业务之一。**

GMSL2 在同一根同轴线缆上工作在**全双工（Full-Duplex）分包传输模式**：
- **前向通道（串行器 → 解串器）**：`3 Gbps` 或 `6 Gbps`，主要承载高速视频数据流，同时回传 I²C 应答与远端 GPIO 状态；
- **反向通道（解串器 → 串行器）**：固定 **`187.5 Mbps`** 的高速串行数字通道，由 SerDes 硬件以**时分复用数据包**方式同时承载多类业务：

```text
载板 MAX9296A (解串器)                                   相机 MAX9295A (串行器)
  ├─ I2C 控制器读写 ──────► [ I2C 控制包  ] ──┐             ┌──► 还原为远端 I2C（配 0x60/0x62/ISP）
  ├─ 内部 FSYNC / MFP5,6 ─► [ GPIO 硬件包 ] ──┼─► 187.5Mbps ┼──► 按 ID=7 硬件直出 MFP7 引脚电平
  ├─ UART 透传 (若启用) ──► [ UART 数据包 ] ──┤   反向通道   ├──► 还原为远端 UART
  └─ 链路校验 / 重传 ─────► [ 链路管理包  ] ──┘             └──► 硬件 CRC 校验与 ARQ 重传
```

- **为何 FSYNC 走“反向通道 GPIO 硬件隧道”而不是走 I²C**：
  1. **运行期零 CPU / 零 I²C 参与**：驱动仅在开流初始化时通过 I²C 配置一次隧道映射（MAX9296A `TX_ID=7` ↔ MAX9295A `MFP7 RX_ID=7`）；之后每一帧的 30 Hz FSYNC 脉冲完全由 SerDes 硬件打包成高优先级 GPIO 包透传，不经 Linux 内核调度，也不占用 I²C 总线。
  2. **微秒级低延迟与同步广播**：I²C 速率仅 `100~400 kHz` 且需串行逐颗寻址，抖动在百微秒至毫秒级；而 GMSL2 `187.5 Mbps` 反向通道的 GPIO 硬件隧道延迟仅数微秒，并可同时广播给 Link A 和 Link B，因此实测两路帧差可稳定锁在 `< 10 µs`（不到半行）。

### 5.3 关键寄存器与时序设计要点
驱动 meta_ar0233c.c（`camera/ar0233c/meta_ar0233c.c#L118-L131`） 参照森云官方 JetPack 5 驱动（`SG8A_ORIN_GMSL2X8_V2`）的 `trig_mode=2/3` 序列，并在板端通过多轮实验打磨了三个关键时序约束：

1. **必须先拉低 `MFP7` 100 ms 退出自由运行**：
   - 相机上电或刚切出 `sync_mode=0` 时，GW5200 仍处于自由运行状态。如果直接把 `MFP7` 改成反向接收并打开 FSYNC，实测两路会保留约 `1.17 ms` 的残留相位差。
   - 因此在 `sync_mode=1/2` 启动前，驱动先关闭 `DES_FSYNC_0 (0x03e0 = 0x0c)` 并向两路串行器写入 `SER 0x02d3 = 0x00` 保持 **`100 ms`**，强制两路相机彻底停帧并复位内部触发状态机，再开启 FSYNC 锁相，冷启即可一次收敛到 `< 10 µs`。
2. **必须先开视频管线（`pipe_enable`）再开 FSYNC**：
   - 实测若在 `VID_EN` 关闭时先写 `0x03e0..0x03ef`，会导致冷启后管线不出帧；驱动严格按 `pipe_enable(true) → 配置 SER MFP7 接收 → 写 DES FSYNC → csi_output(true)` 的顺序执行。
3. **`sync_mode=1` 排空窗口必须为 `160 ms`**：
   - `sync_mode=0` 下 `VID_LOCK` 后等待 `50 ms` 即可零短帧；但在 `sync_mode=1` 下相机从停帧到被 FSYNC 拉起锁相的过渡帧稍长，实测 `100 ms` 时偶发 63 行尾帧短帧，提高到 **`160 ms`** 后 10/10 轮冷启及 `firstframe_cycles.py` 均为 `0` 短帧。

### 5.4 板端 `sync_mode` 三种模式详解

驱动通过模块参数 `sync_mode` 提供 3 种模式（定义于 meta_ar0233c.c（`camera/ar0233c/meta_ar0233c.c#L66-L69`））：

#### 模式 0：`sync_mode=0` — Free-run 自由运行（默认）
- **寄存器行为**：
  - `DES 0x03e0 = 0x0c`（关闭内部 FSYNC）；
  - `SER 0x02d3 = 0x10`（将远端 `MFP7` 拉为恒定高电平）；
  - `VID_LOCK` 后排空 **`50 ms`**。
- **特点**：无需任何同步脉冲、单路/双路开流最快、最稳健；两路各自按内部晶振 30 fps 出帧，相位独立且随时间缓慢漂移。
- **适用场景**：单路调试、常规图像验收、无多路帧级对齐需求的场景。

#### 模式 1：`sync_mode=1` — MAX9296A 片上内部 30 Hz FSYNC 硬同步（已实测验收）
- **寄存器行为**：
  - 先写 `DES 0x03e0 = 0x0c` + `SER 0x02d3 = 0x00` 保持 `100 ms` 退出自由运行；
  - 打开视频管线后，写 `SER 0x02d3 = 0x84`、`0x02d5 = 0x07`（启用 `MFP7` GMSL2 反向接收，`RX_ID = 7`）；
  - 写入 U20 内部 30 Hz FSYNC 序列（`deserializer_fsync_30hz`）：
    - `0x03e2 = 0xa0`、`0x03ea = 0x00`、`0x03eb = 0x00`（关闭自动模式及帧间相位偏移）；
    - `0x03e7 = 0x0c`、`0x03e6 = 0xb7`、`0x03e5 = 0x35`（周期寄存器 `0x0CB735 = 833,333`，对应内部 25 MHz 晶振下 `25,000,000 / 833,333 = 30.000 Hz`）；
    - `0x03f1 = 0x38`（`FSYNC_TX_ID = 7`，低 3 位为其它标志，`7 << 3 = 0x38`）；
    - `0x03ef = 0xc2`（选择内部 25 MHz 时钟源、手动周期模式）；
    - `0x03e0 = 0x00`（启动内部 FSYNC 输出，双链路同相触发）；
  - `VID_LOCK` 后排空 **`160 ms`**。
- **板端实测验证**：
  - **动态改频证据**：将周期临时改为 20 Hz（`0x1312d0`）时，两路实测帧周期精确跟随到 `49.996 ms`；将 `SER 0x02d3` 清零立即停帧，证明两路严格受控于 U20 同步脉冲。
  - **10 轮冷启回归**：10/10 通过，`0` `corr_err`/`uncorr_err`，各轮平均帧差 `|skew_avg| <= 8.2 µs`，全部单帧落在 `[-25.0, +25.0] µs`（`< 1 行` = `29.6 µs`）。
  - **150 帧（5 s）持续双路**：`0` 错误，均值帧差 `-0.35 µs`（`[-22.0, +18.0] µs`），无自由运行漂移。
- **适用场景与边界**：**不依赖载板 CPLD / Orin GPIO18**，当前 J15 Port1 + Port2 双目硬同步开箱即用。局限在于同步源来自单颗解串器 U20，若未来扩展到多颗解串器（最多 4 颗 / 8 路）之间跨片同步，则需切换至 `sync_mode=2`。

#### 模式 2：`sync_mode=2` — 外部触发转发（U20 `MFP5`/`MFP6` → 远端 `MFP7`）
- **寄存器行为**：
  - 同样先写 `DES 0x03e0 = 0x0c` + `SER 0x02d3 = 0x00` 保持 `100 ms` 退出自由运行；
  - 写 `SER 0x02d3 = 0x04`、`0x02d5 = 0x07`（外部触发模式下的 `MFP7` 反向接收，`RX_ID = 7`）；
  - 写入 U20 外部输入透传序列（`deserializer_ext_fsync`）：
    - `0x0003 = 0x40`（释放复用引脚冲突）；
    - `0x02bf = 0x83`、`0x02c0 = 0xa7`（`MFP5` 设为输入并发送至反向隧道 `TX_ID = 7`）；
    - `0x02c2 = 0x83`、`0x02c3 = 0xa7`（`MFP6` 设为输入并发送至反向隧道 `TX_ID = 7`）；
  - **有限等待 `VID_LOCK`**：若外部触发脉冲在 `open("/dev/videoX")` 前已在运行，驱动等待 `VID_LOCK` 并在锁定后排空 `160 ms` 以实现 0 短帧；若脉冲尚未启动，有限超时后静默返回，避免卡死 `open()`。
- **Meta 载板硬件链路与实测状态**：
  - 硬件路径：`Orin PQ.04 (gpiochip0 line 104 / ORIN_GPIO_18)` → `R541` → `Q87` → `CPLD B11` → 1 拖 8 透传 → `Q32/34/38/42` → 全部 4 颗 MAX9296A（U22/U21/U20/U19）的 `MFP5/MFP6`（整条链路净反相：`PQ.04=0` → `MFP5/6=1`，`PQ.04=1` → `MFP5/6=0`）。
  - 2026-12-22 重刷 CPLD 后已全链路验收通过：4 颗解串器 8 路 `MFP5/6` 同步跟随 `PQ.04`；10 Hz / 20 Hz / 30 Hz 外触发精确跟踪（`99.98 ms` / `50.001 ms` / `33.333 ms`）；5 轮 30 Hz 冷启 5/5 PASS，`err=0/0`（0 短帧），均值帧差 `|skew_avg| <= 4.5 µs`（`< 1 行`）。
- **适用场景**：跨 4 颗解串器（8 路相机）统一同步，或与激光雷达/IMU 共享同一路外部 PPS/PWM 硬件同步脉冲。

### 5.5 三种模式全景对照

| 对比项 | `sync_mode=0`（默认） | `sync_mode=1`（片上 FSYNC） | `sync_mode=2`（外部触发） |
| --- | --- | --- | --- |
| 同步时钟源 | 各相机内部晶振 | U20 内部 25 MHz 晶振（30 Hz） | 外部输入 U20 `MFP5`/`MFP6` |
| 远端 `MFP7` 配置 | `0x02d3=0x10`（常高） | `0x02d3=0x84, 0x02d5=0x07` | `0x02d3=0x04, 0x02d5=0x07` |
| 开流前 `MFP7` 拉低复位 | 不需要 | 需要（拉低 `100 ms`） | 需要（拉低 `100 ms`） |
| `power_on` 等 `VID_LOCK` | 是（排空 `50 ms`） | 是（排空 `160 ms`） | 有限等待（有脉冲排空 `160 ms` 零短帧，无脉冲静默返回） |
| 双路同步精度 | 无锁相（随机偏移 + 漂移） | `< 1 行`（均值 `<= 8.2 µs`，零漂移） | `< 1 行`（均值 `<= 4.5 µs`，10/20/30 Hz 精确跟踪） |
| 可同步范围 | 仅单路各自独立 | 同片 MAX9296A 下两路（A+B） | 全部 4 颗 MAX9296A（8 路）及外设 |
| 当前板端状态 | 已验证，0 短帧 | 已验证，10/10 冷启 0 错误 | 已验证，5/5 30 Hz 冷启 0 错误 |

### 5.6 切换方式与注意事项
- **加载模块时指定**：
  ```bash
  sudo modprobe meta_ar0233c sync_mode=1
  ```
- **运行期免卸载切换**（参数权限为 `0644`）：
  1. 先停止所有正在占用 `/dev/video0`、`/dev/video1` 的采集进程（确保驱动引用计数 `power_users` 归 0，触发 `group_video_stop`）；
  2. 写入新模式，下一次 `open()` 自动按新模式初始化：
  ```bash
  echo 1 | sudo tee /sys/module/meta_ar0233c/parameters/sync_mode   # 切换为 U20 内部 30 Hz 硬同步
  echo 0 | sudo tee /sys/module/meta_ar0233c/parameters/sync_mode   # 恢复默认 free-run
  echo 2 | sudo tee /sys/module/meta_ar0233c/parameters/sync_mode   # 切换为外部 MFP5/6 转发
  cat /sys/module/meta_ar0233c/parameters/sync_mode                 # 查看当前模式
  ```
- 若在某一路仍在采集时修改 `sync_mode`，不会打断当前已激活的流，直到全部设备关闭后重新打开才会按新模式重新配置 SerDes。

### 5.7 三种 `sync_mode` 的测试原理、验证方法与实测命令

#### 一、如何区分“真硬同步”与“假同步（退化为自由运行）”？
调试多路相机同步时，最容易踩的坑是“看到 30 fps 出图就以为外触发成功了”——实际上只要远端 `MFP7` 悬空或保持高电平，AR0233C 也会按自身晶振以 30 fps 自由运行。工程验收必须同时满足以下 **3 个黄金判据**：

1. **改频跟踪（决定性证据）**：临时把触发源频率改为 **20 Hz（周期 `50.0 ms`）** 或 **10 Hz（周期 `100.0 ms`）**。若相机实际帧间隔严格跟着变成 `50.0 ms` / `100.0 ms`，则 100% 证明曝光受控于外部/解串器同步源而非模组晶振；若仍停在 `33.33 ms`，则实际仍在自由运行。
2. **停脉对照（控制权验证）**：停止脉冲并确保 `MFP7` 被锁到低电平（`0`），相机应立刻停帧（0 帧或仅出完最后 1 帧）。
3. **双路时间戳偏差与零漂移（精度验收）**：从 `v4l2-ctl --verbose` 抓取内核给每帧打上的硬件时间戳 `ts: <秒>.<微秒>`，对同序号帧求差 `skew_us = (ts_B - ts_A) × 10⁶`（若两进程开流相差 1 帧需先按 1 帧周期对齐）：
   - **硬同步合格标准**：均值帧差 `|skew_avg| < 29.6 µs`（`< 1 行`），长时间持续采集（如 150 帧）首尾均值无单向漂移，且 `dmesg` 新增 `corr_err = 0`、`uncorr_err = 0`。

---

#### 二、`sync_mode = 0`（Free-run 自由运行）测试方法与命令
- **测试目的**：确认基础链路稳定、验证首帧 0 短帧，同时测出自由运行基线（随机初始相位 + 缓慢漂移），用于和 `sync_mode=1/2` 对比。
- **测试命令**（以当前接入的 `/dev/video-ch1`、`/dev/video-ch2` 为例，其它通道替换设备名即可）：
```bash
# 1. 切换到 sync_mode=0（确保无进程占用 /dev/video*）
echo 0 | sudo tee /sys/module/meta_ar0233c/parameters/sync_mode

# 2. 双路并发 150 帧并测帧周期、帧差、漂移与 VI 错误增量
sudo python3 -c '
import subprocess, re
def err():
    d = subprocess.check_output(["dmesg"], text=True)
    return len(re.findall(r"corr_err", d)), len(re.findall(r"uncorr_err", d))
def ts(s): return [float(m) for m in re.findall(r"ts:\s+([0-9]+\.[0-9]+)", s)]

c0, u0 = err()
pa = subprocess.Popen(["v4l2-ctl","-d","/dev/video-ch1","--set-fmt-video=width=1920,height=1080,pixelformat=UYVY","--stream-mmap=4","--stream-count=150","--stream-to=/dev/null","--verbose"], stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
pb = subprocess.Popen(["v4l2-ctl","-d","/dev/video-ch2","--set-fmt-video=width=1920,height=1080,pixelformat=UYVY","--stream-mmap=4","--stream-count=150","--stream-to=/dev/null","--verbose"], stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
ta, tb = ts(pa.communicate()[0]), ts(pb.communicate()[0])
c1, u1 = err()
diffs = [(b - a) * 1e6 for a, b in zip(ta, tb)]
print(f"n={len(ta)}/{len(tb)} dt={(ta[-1]-ta[0])/(len(ta)-1)*1e3:.3f}/{(tb[-1]-tb[0])/(len(tb)-1)*1e3:.3f}ms err={c1-c0}/{u1-u0}")
print(f"free-run skew_us: head10={sum(diffs[:10])/10:+.1f} tail10={sum(diffs[-10:])/10:+.1f} drift={(sum(diffs[-10:])-sum(diffs[:10]))/10:+.1f}us")
'

# 3. 多轮首帧完整性回归（验证 0/10 短帧）
sudo python3 /home/orin/test/gmsl/firstframe_cycles.py /dev/video-ch1 10 8
```
- **预期现象**：`err=0/0`、`dt ≈ 33.331 ms`，但两路初始相位差为随机值（如几毫秒至十几毫秒），且 5 秒内可见约 `10~15 µs` 晶振漂移。

---

#### 三、`sync_mode = 1`（MAX9296A 片上内部 30 Hz FSYNC）测试方法与命令
- **测试目的**：验证同一颗 MAX9296A 下两路相机的冷启锁相稳定性、亚行级同步精度、零漂移与 0 短帧。
- **1. 5 轮双路冷启回归验收命令**：
```bash
echo 1 | sudo tee /sys/module/meta_ar0233c/parameters/sync_mode

sudo python3 -c '
import subprocess, re
def err():
    d = subprocess.check_output(["dmesg"], text=True)
    return len(re.findall(r"corr_err", d)), len(re.findall(r"uncorr_err", d))
def ts(s): return [float(m) for m in re.findall(r"ts:\s+([0-9]+\.[0-9]+)", s)]

for cyc in range(1, 6):
    c0, u0 = err()
    pa = subprocess.Popen(["v4l2-ctl","-d","/dev/video-ch1","--set-fmt-video=width=1920,height=1080,pixelformat=UYVY","--stream-mmap=4","--stream-count=25","--stream-to=/dev/null","--verbose"], stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
    pb = subprocess.Popen(["v4l2-ctl","-d","/dev/video-ch2","--set-fmt-video=width=1920,height=1080,pixelformat=UYVY","--stream-mmap=4","--stream-count=25","--stream-to=/dev/null","--verbose"], stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
    ta, tb = ts(pa.communicate()[0]), ts(pb.communicate()[0])
    c1, u1 = err()
    diffs = [(b - a) * 1e6 for a, b in zip(ta, tb)]
    if abs(sum(diffs)/len(diffs)) > 16666:
        diffs = [(b - a) * 1e6 for a, b in (zip(ta[1:], tb[:-1]) if sum(diffs) > 0 else zip(ta[:-1], tb[1:]))]
    print(f"cyc {cyc}: n={len(ta)}/{len(tb)} dt={(ta[-1]-ta[0])/(len(ta)-1)*1e3:.3f}/{(tb[-1]-tb[0])/(len(tb)-1)*1e3:.3f}ms skew_avg={sum(diffs)/len(diffs):+.1f}us [{min(diffs):+.1f},{max(diffs):+.1f}] err={c1-c0}/{u1-u0}")
'
```
- **2. 动态改频反证（20 Hz）原理与命令**：
  - MAX9296A 内部 FSYNC 晶振为 `25 MHz`，周期计数 `N = 25,000,000 / f`。30 Hz 为 `833,333 = 0x0CB735`，20 Hz 为 `1,250,000 = 0x1312D0`。
  - 在 `sync_mode=1` 持续采流期间（以 U22 `0x48` 为例，若测 U20 改为 `0x68`），动态改写周期寄存器 `0x03e7/0x03e6/0x03e5`：
  ```bash
  # 在另一终端先跑 v4l2-ctl -d /dev/video-ch1 ... --stream-count=200 --verbose 观察实时帧率
  # 临时改为 20 Hz（0x1312D0）→ 帧间隔应立刻变为 ~50.0 ms（20.00 fps）
  sudo i2ctransfer -f -y 2 w3@0x48 0x03 0xe7 0x13
  sudo i2ctransfer -f -y 2 w3@0x48 0x03 0xe6 0x12
  sudo i2ctransfer -f -y 2 w3@0x48 0x03 0xe5 0xd0

  # 恢复 30 Hz（0x0CB735）→ 帧间隔立刻回到 ~33.33 ms（30.00 fps）
  sudo i2ctransfer -f -y 2 w3@0x48 0x03 0xe7 0x0c
  sudo i2ctransfer -f -y 2 w3@0x48 0x03 0xe6 0xb7
  sudo i2ctransfer -f -y 2 w3@0x48 0x03 0xe5 0x35
  ```
- **预期现象**：各轮冷启 `err=0/0`、`dt = 33.331~33.332 ms`、`|skew_avg| <= 8.2 µs`（`< 1 行`）；改频至 `0x1312D0` 后帧周期精准跟随至 `~50.0 ms`。

---

#### 四、`sync_mode = 2`（外部 `ORIN_GPIO_18 → CPLD 1拖8 → MFP5/6` 触发）测试方法与命令
`sync_mode=2` 依赖外部硬件脉冲，建议严格按 **“先测电信号连通性 → 再测改频与 30 Hz 同步验收”** 两步执行：

##### 步骤 A：验证 `PQ.04 → CPLD 1拖8 → 4 颗 MAX9296A MFP5/6` 电信号连通与极性
- **测试原理**：
  - 将 4 颗 MAX9296A 的 `0x0003` 置 `0x40`（关闭 UART 复用），`0x02bf`（MFP5）与 `0x02c2`（MFP6）置 `0x81`（高阻输入 `OUT_DIS=1`）；
  - 用 `gpioset` 切换 `PQ.04`（`gpiochip0 line 104`），读取 `0x02bf`/`0x02c2` 的 **bit3（`GPIO_IN`）**：`0x89` = `1`（1.8 V），`0x81` = `0`（0 V）。
  - **额外硬件排查技巧（40 kΩ 内阻法）**：若某引脚恒读 `0`，可在保持 `OUT_DIS=1`（`0x01`）下把 `GPIO_B`（`0x02c0`/`0x02c3`）高两位切为 `01`（内部 40 kΩ 上拉）：若读值翻成 `1`，说明外部悬空高阻（电阻未贴或 CPLD 未驱动）；若仍死锁 `0`，说明外部 N-MOS 管正被 CPLD 恒高导通强拉到地。
- **验证命令**（测完自动恢复原寄存器）：
```bash
sudo python3 -c '
import subprocess, time
des = ["0x48", "0x4a", "0x68", "0x6c"]
rd = lambda a, r: int(subprocess.check_output(["i2ctransfer","-f","-y","2",f"w2@{a}",f"0x{r>>8:02x}",f"0x{r&255:02x}","r1"], text=True), 16)
wr = lambda a, r, v: subprocess.check_call(["i2ctransfer","-f","-y","2",f"w3@{a}",f"0x{r>>8:02x}",f"0x{r&255:02x}",f"0x{v:02x}"])
saved = {a: {r: rd(a, r) for r in (0x0003, 0x02bf, 0x02c2)} for a in des}
try:
    for a in des: wr(a, 0x0003, 0x40); wr(a, 0x02bf, 0x81); wr(a, 0x02c2, 0x81)
    for val in (0, 1, 0, 1):
        p = subprocess.Popen(["gpioset", "--mode=signal", "gpiochip0", f"104={val}"])
        time.sleep(0.05)
        st = "  ".join(f"{a}:M5={(rd(a,0x02bf)>>3)&1}/M6={(rd(a,0x02c2)>>3)&1}" for a in des)
        print(f"PQ.04={val} -> {st}")
        p.terminate(); p.wait()
finally:
    subprocess.run(["gpioset", "gpiochip0", "104=0"], check=False)
    for a, m in saved.items():
        for r, v in m.items(): wr(a, r, v)
'
```
- **预期现象**（净反相 1 拖 8）：`PQ.04=0` 时全部 4 颗芯片均为 `M5=1/M6=1`；`PQ.04=1` 时全部均为 `M5=0/M6=0`。

##### 步骤 B：端到端外触发采帧（10 Hz / 20 Hz / 30 Hz 改频与同步验收）
- **为什么不能用 `while true; do gpioset ...; done` 发 30 Hz 脉冲？**
  - 每次 `fork/exec` `gpioset` 进程会引入数毫秒级调度抖动，导致帧周期漂移不稳；
  - 正确做法是直接打开 `/dev/gpiochip0` 字符设备，用 Linux 内核 `ioctl`（`GPIO_GET_LINEHANDLE_IOCTL` + `GPIOHANDLE_SET_LINE_VALUES_IOCTL`）配合 `time.monotonic_ns()` 绝对时间点翻转 `PQ.04`，抖动可压到几十微秒以内（若用于量产则更推荐硬件 PWM / 外部同步盒）。
- **极性与脉冲波形说明**：
  - 因为 `PQ.04 → CPLD → MFP5/6` 整条链路净反相：平时将 `PQ.04` 保持 **`1`**（使 `MFP5/6` 处于低电平 `0`），每周期将 `PQ.04` 拉低 **`0`** 持续 `2 ms` 再拉回 **`1`**，即在全部 8 路 `MFP5/6` 上产生一个标准 `2 ms` 宽度的 **高电平正脉冲**，上升沿精准触发 8 路相机同时曝光。
  - **开流顺序建议**：先启动外部脉冲、再调用 `open()` / `v4l2-ctl`，驱动在 `power_on` 中就能立即等到 `VID_LOCK` 并排空 `160 ms`，实现 **`err=0/0`（0 短帧）**。
- **一键测试命令**（修改末尾 `HZ=30` 为 `10` 或 `20` 即可做改频验证）：
```bash
echo 2 | sudo tee /sys/module/meta_ar0233c/parameters/sync_mode

sudo python3 -c '
import subprocess, os, fcntl, struct, time, threading, re

HZ = 30          # 可改为 10 / 20 / 30 做改频验证
NFRAMES = 25
DEV_A, DEV_B = "/dev/video-ch1", "/dev/video-ch2"

GPIO_GET_LINEHANDLE_IOCTL = 0xc16cb403
GPIOHANDLE_SET_LINE_VALUES_IOCTL = 0xc040b409
GPIOHANDLE_REQUEST_OUTPUT = 0x02

class GpioLine:
    def __init__(self, chip, line, init_val=1):
        self.cfd = os.open(chip, os.O_RDWR)
        req = bytearray(64*4 + 4 + 64 + 32 + 4 + 4)
        struct.pack_into("<I", req, 0, line)
        struct.pack_into("<I", req, 64*4, GPIOHANDLE_REQUEST_OUTPUT)
        req[64*4 + 4] = init_val
        req[64*4 + 4 + 64 : 64*4 + 4 + 64 + 8] = b"gmsl_trg"
        struct.pack_into("<I", req, 64*4 + 4 + 64 + 32, 1)
        fcntl.ioctl(self.cfd, GPIO_GET_LINEHANDLE_IOCTL, req)
        self.lfd = struct.unpack_from("<i", req, 64*4 + 4 + 64 + 32 + 4)[0]
        self.buf = bytearray(64)
    def set(self, v):
        self.buf[0] = 1 if v else 0
        fcntl.ioctl(self.lfd, GPIOHANDLE_SET_LINE_VALUES_IOCTL, self.buf)
    def close(self): os.close(self.lfd); os.close(self.cfd)

def err():
    d = subprocess.check_output(["dmesg"], text=True)
    return len(re.findall(r"corr_err", d)), len(re.findall(r"uncorr_err", d))
def ts(s): return [float(m) for m in re.findall(r"ts:\s+([0-9]+\.[0-9]+)", s)]

gpio = GpioLine("/dev/gpiochip0", 104, 1)  # PQ.04=1 -> MFP5/6=0 (空闲低)
stop = threading.Event()
def pulser():
    period_ns = int(1e9 / HZ)
    next_t = time.monotonic_ns()
    while not stop.is_set():
        gpio.set(0)                         # MFP5/6=1（触发正脉冲）
        t_end = next_t + 2_000_000          # 2 ms 脉宽
        while time.monotonic_ns() < t_end: time.sleep(0.0002)
        gpio.set(1)                         # MFP5/6=0
        next_t += period_ns
        rem = (next_t - time.monotonic_ns()) / 1e9
        if rem > 0.001: time.sleep(rem - 0.0005)
        while time.monotonic_ns() < next_t and not stop.is_set(): pass

t = threading.Thread(target=pulser); t.start()
time.sleep(0.15)  # 先起脉冲再开流 -> 驱动 power_on 可完成 VID_LOCK + 160ms 排空，实现 0 短帧
try:
    c0, u0 = err()
    pa = subprocess.Popen(["v4l2-ctl","-d",DEV_A,"--set-fmt-video=width=1920,height=1080,pixelformat=UYVY","--stream-mmap=4",f"--stream-count={NFRAMES}","--stream-to=/dev/null","--verbose"], stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
    pb = subprocess.Popen(["v4l2-ctl","-d",DEV_B,"--set-fmt-video=width=1920,height=1080,pixelformat=UYVY","--stream-mmap=4",f"--stream-count={NFRAMES}","--stream-to=/dev/null","--verbose"], stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
    ta, tb = ts(pa.communicate(timeout=10)[0]), ts(pb.communicate(timeout=10)[0])
    c1, u1 = err()
    diffs = [(b - a) * 1e6 for a, b in zip(ta, tb)]
    half_p = 5e5 / HZ
    if abs(sum(diffs)/len(diffs)) > half_p:
        diffs = [(b - a) * 1e6 for a, b in (zip(ta[1:], tb[:-1]) if sum(diffs) > 0 else zip(ta[:-1], tb[1:]))]
    print(f"sync_mode=2 ({HZ} Hz): n={len(ta)}/{len(tb)} dt={(ta[-1]-ta[0])/(len(ta)-1)*1e3:.3f}/{(tb[-1]-tb[0])/(len(tb)-1)*1e3:.3f}ms skew_avg={sum(diffs)/len(diffs):+.1f}us [{min(diffs):+.1f},{max(diffs):+.1f}] err={c1-c0}/{u1-u0}")
finally:
    stop.set(); t.join()
    gpio.set(0); gpio.close()
'
```
- **预期现象**：
  - `HZ=10` → `dt ≈ 100.0 ms`，`|skew_avg| < 10 µs`；
  - `HZ=20` → `dt ≈ 50.0 ms`，`|skew_avg| < 10 µs`；
  - `HZ=30` → `dt ≈ 33.333 ms`，`|skew_avg| <= 4.5 µs`（`< 1 行`），`err=0/0`（0 短帧）；
  - 若停掉脉冲并保持 `PQ.04=1`（`MFP5/6=0`），相机会在最后 1 个脉冲出完帧后彻底停帧。

---

## 六、板端与主机调试命令详解

本节与调试文档 Meta/gmsl/README.md（`README.md#调试过程常用命令清单`） 的命令清单一一对应，对每条命令的**参数含义、底层工作原理、正常返回值与注意事项**进行详细拆解。

### 6.1 板端登录与网络物理层排查

```bash
ssh orin@192.168.55.1                     # 通过 USB 虚拟网口 l4tbr0 登录（免依赖外置网线）
ssh orin@192.168.3.2                      # 通过载板有线千兆网口 end1 登录
sudo minicom -D /dev/ttyUSB0 -b 115200    # 串口调试终端（网络不可达或查内核崩溃日志时兜底）
```

- **`192.168.55.1`（`l4tbr0`）**：Jetson USB Device 口虚拟出的 RNDIS/CDC-ECM 网卡，只要主机与板子连了 USB 线且系统进入 Linux 即可连通，速度远快于串口且不依赖外部交换机。
- **`minicom -D /dev/ttyUSB0 -b 115200`**：`-D` 指定主机侧 USB 转串口设备节点，`-b 115200` 为 Jetson UART 控制台波特率。

```bash
ip -br link show end1                     # 简洁查看 end1 链路 UP/DOWN 状态和 MAC 地址
sudo ethtool end1                         # 查看协商速率（1000Mb/s）、双工模式及 Link detected
sudo ethtool --cable-test end1            # 触发 PHY（Marvell 88E1512）内置 TDR 时域反射线缆诊断
```

- **`ethtool --cable-test end1` 原理**：利用以太网 PHY 芯片内置的 **TDR（Time-Domain Reflectometry，时域反射）** 功能，向 4 对双绞线（Pair A/B/C/D）发射测试脉冲并测量反射时间，直接判断是 `OK`（正常接通）、`Open Circuit`（开路，并给出故障距离，例如 2026-12-19 实测 5.6–6.4 m 开路从而一举定位网口松动）还是 `Short`（短路），无需先拆机或怀疑驱动。

---

### 6.2 I²C 总线、PoC 供电与 SerDes 寄存器只读检查

```bash
i2cdetect -l                              # 列出 Linux 注册的所有 I2C 适配器及其硬件基地址
sudo i2cdetect -y -r 7                    # 只读探测 i2c-7（CPLD/MCU 总线）上的所有 7 位从机地址
```

- **`-y`**：跳过交互式确认提示；**`-r`**：强制使用 SMBus Read Byte 探测方式（比默认的 Quick Write 更安全，适合对未知芯片总线做只读扫描，避免误写状态寄存器）。

```bash
# 逐寄存器读取 MAX20087（0x28 对应 J12，0x29 对应 J15）的 4 路电流 ADC（0x06~0x09）
for a in 0x28 0x29; do
  echo -n "PoC $a ADC1..4: "
  for r in 0x06 0x07 0x08 0x09; do sudo i2ctransfer -y 0 w1@$a $r r1 | tr '\n' ' '; done
  echo
done
```

- **语法拆解与实测坑提醒**：
  - `0`：总线号（`/dev/i2c-0`）；`w1@0x28 0x06`：MAX20087 为 **8 位寄存器地址**（`w1`），`0x06~0x09` 分别为 `ADC1~ADC4`；
  - **为什么必须逐寄存器单读（`r1`）而不能 `w1@0x28 0x00 r10`**：实测 MAX20087 从 `0x00` 连续读 10 字节时，`0x06~0x09` 会读回全 `0x00`；逐寄存器单读才能读出真实电流原码（正常接一颗 AR0233C 约为 `0x1e~0x20`）。
  - **Meta 载板实测对称映射**：`0x28`（U25）负责 J12、`0x29`（U26）负责 J15；两颗芯片均满足 **`OUT1(0x06)/OUT3(0x08) → Port1/Port2`**、**`OUT2(0x07)/OUT4(0x09) → Port3/Port4`**。

```bash
for a in 0x48 0x4a 0x68 0x6c; do
  echo -n "DES $a: "
  sudo i2ctransfer -f -y 2 w2@$a 0x00 0x0d r1 | tr '\n' ' '
  sudo i2ctransfer -f -y 2 w2@$a 0x00 0x10 r1 | tr '\n' ' '
  sudo i2ctransfer -f -y 2 w2@$a 0x00 0x13 r1
done
```

- **为什么用 `w2` 而不是 `w1`**：MAX9296A 和 MAX9295A 内部采用 **16 位大端寄存器地址**，例如读 `0x0013` 必须写 2 个字节 `0x00 0x13`。
- **为什么要加 `-f`**：当 `meta_ar0233c.ko` 加载后，内核 I²C 子系统已将 `0x68`、`0x60`、`0x62` 标记为“驱动占用（busy）”，不加 `-f` 会报 `Device or resource busy`；**`-f`（force）** 允许用户态在驱动绑定状态下强制访问，**排查时务必只做读操作，不要在采集运行期随意强制写寄存器**。
- **三个寄存器正常值速查**：
  - `0x000d`（`DEV_ID`）：MAX9296A 固定返回 **`0x94`**（MAX9295A 返回 `0x91`）；
  - `0x0010`（`CTRL0`）：低 2 位反映使能的链路（`0x01`=Link A、`0x02`=Link B、`0x03`=双链聚合）；
  - `0x0013`（`CTRL3`）：**bit3（`0x08`）为物理链路锁定标志 `LOCKED`**——单链 A 锁常为 `0xda`、单链 B 锁常为 `0xea`、A+B 双链锁为 `0xfa`、未锁定为 `0x12`。

```bash
sudo i2ctransfer -f -y 2 w2@0x68 0x01 0x1a r1   # Pipe Y VIDEO_RX8（Link A / CH5）
sudo i2ctransfer -f -y 2 w2@0x68 0x01 0x2c r1   # Pipe Z VIDEO_RX8（Link B / CH6）
sudo i2ctransfer -f -y 2 w2@0x68 0x03 0x12 r1   # BACKTOP11 视频缓冲溢出计数
sudo i2ctransfer -f -y 2 w2@0x68 0x03 0xe0 r1   # DES_FSYNC_0 内部同步使能寄存器
sudo i2ctransfer -f -y 2 w2@0x60 0x02 0xd3 r3   # Link A 串行器 MAX9295A MFP7 的 GPIO_A/B/C
sudo i2ctransfer -f -y 2 w2@0x62 0x02 0xd3 r3   # Link B 串行器 MAX9295A MFP7 的 GPIO_A/B/C
```

- **`0x011a` / `0x012c`（`VIDEO_RX8`）**：正常出流时返回 **`0x62`**（bit6=`VID_LOCK`=1 表示视频时序已锁定，bit5=`VID_PKT_DET`=1 表示检测到视频包）；若 bit6 为 0 说明相机尚未出图或 Stream ID 路由不匹配。
- **`0x0312`（`BACKTOP11`）**：正常应为 `0x00`；非零表示 MAX9296A 内部 FIFO 出现溢出（通常是 CSI 输出未打开或速率低于前向带宽）。
- **`0x03e0`（`DES_FSYNC_0`）**：`0x0c` 表示片上 FSYNC 关闭（`sync_mode=0/2`）；`0x00` 表示手动内部 FSYNC 已开启（`sync_mode=1`）。
- **`0x02d3 r3`（`MFP7` 的 `GPIO_A/B/C` = `0x02d3/0x02d4/0x02d5`）**：
  - `sync_mode=0` 正常读回 `0x10 ...`（常高自由运行）；
  - `sync_mode=1` 正常读回 `0x84 ... 0x07`（反向接收开启且 `RX_ID=7`）；
  - `sync_mode=2` 正常读回 `0x04 ... 0x07`（外部触发接收开启且 `RX_ID=7`）。

---

### 6.3 驱动编译、部署、热重载与参数核验

```bash
# [主机] 编译驱动和双容量 DTB，并检查元数据与哈希值
bash Meta/camera/ar0233c/build.sh
modinfo Meta/camera/ar0233c/build/meta_ar0233c.ko
sha256sum Meta/camera/ar0233c/build/meta_ar0233c.ko
```

- **`build.sh`**：调用主机 `BSP/build-meta` 下已编译好的内核树和 NVIDIA OOT `Module.symvers` 交叉编译 `meta_ar0233c.ko`，并用 `dtc`/`fdtoverlay` 生成 32GB/64GB 完整 DTB。
- **`modinfo`**：核对 `vermagic` 是否严格匹配板端 `6.8.12-tegra SMP preempt mod_unload modversions aarch64`（不匹配会被内核拒绝加载），并确认模块参数 `parm: sync_mode` 已导出。
- **`sha256sum`**：部署前后比对主机与板端 `.ko` 哈希，防止因为 `depmod` 路径优先级或复制遗漏导致加载了旧版驱动。

```bash
# [板端] 安装到内核 updates 目录并更新模块索引
sudo install -m 644 /tmp/meta_ar0233c.ko /lib/modules/$(uname -r)/updates/drivers/media/i2c/meta_ar0233c.ko
sudo depmod -a
```

- **为什么放到 `updates/` 目录**：Linux `modprobe` 默认优先加载 `/lib/modules/<kver>/updates/` 下的外部覆盖模块，无需改动内核自带目录；`depmod -a` 会重新生成 `modules.dep` 与设备树 compatible 别名索引（`of:N*T*Csensing,meta-ar0233c-yuv`），否则 `modprobe` 找不到新模块或依赖关系。

```bash
# [板端] 免重启安全热替换内核模块
sudo sh -c '
echo 2-001b > /sys/bus/i2c/drivers/meta_ar0233c/unbind 2>/dev/null || true
echo 2-001c > /sys/bus/i2c/drivers/meta_ar0233c/unbind 2>/dev/null || true
rmmod meta_ar0233c 2>/dev/null || true
modprobe meta_ar0233c sync_mode=1
'
```

- **为什么不能直接 `rmmod meta_ar0233c`**：因为 `2-001b` 和 `2-001c` 两个 V4L2 子设备已被 `tegra-capture-vi` 异步绑定，导致模块引用计数 `refcnt=2`，直接 `rmmod` 会报错 `Module meta_ar0233c is in use`。必须先向 `/sys/bus/i2c/drivers/meta_ar0233c/unbind` 写入两个 I²C 设备号解除绑定（卸载 `/dev/video0`、`/dev/video1`），计数归零后再 `rmmod` 和 `modprobe`，整个过程**无需重启开发板**。

---

### 6.4 `sync_mode` 运行期切换

```bash
cat /sys/module/meta_ar0233c/parameters/sync_mode
echo 1 | sudo tee /sys/module/meta_ar0233c/parameters/sync_mode
```

- **原理**：驱动里用 `module_param(sync_mode, int, 0644)` 导出该参数，权限 `0644` 允许 root 在运行期直接改写 `/sys/module/.../parameters/sync_mode`。
- **关键前提**：修改前务必确保没有进程占用 `/dev/video0` 或 `/dev/video1`（可用 `fuser /dev/video0 /dev/video1` 检查）。因为驱动只在 `power_users` 从 `0 → 1` 的首次 `open()` 中执行 `group_video_start()`，若仍有进程在流中，新值不会立即生效。

---

### 6.5 V4L2 拓扑查看、单/双路采帧与同步实拍转 PNG

```bash
v4l2-ctl --list-devices                   # 列出所有 V4L2 视频节点及其驱动名
media-ctl -p                              # 打印完整的 Media Controller 拓扑图（Sensor -> NVCSI -> VI）
```

- **核对重点**：`media-ctl -p` 中确认各路 `meta_ar0233c 2-00XX` 的 `ENABLED` 链路分别连到哪个 `/dev/videoX`。安装 `camera/ar0233c/99-meta-ar0233c-gmsl.rules` 后，直接用固定软链接 `/dev/video-ch1..8` 或 `/dev/video-j12-p1..4`、`/dev/video-j15-p1..4` 即可，无需每次重查序号。

```bash
v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=1920,height=1080,pixelformat=UYVY \
  --stream-mmap=4 \
  --stream-skip=15 \
  --stream-count=1 \
  --stream-to=/tmp/cam0.uyvy \
  --verbose
```

- **逐参数解释**：
  - `-d /dev/video0`：指定 V4L2 视频节点；
  - `--set-fmt-video=width=1920,height=1080,pixelformat=UYVY`：下发 `VIDIOC_S_FMT`，将分辨率和像素格式锁定为 1080p UYVY（单帧固定 `1920×1080×2 = 4,147,200` 字节）；
  - `--stream-mmap=4`：通过 `VIDIOC_REQBUFS` 申请 4 个内核连续 DMA 环形缓冲（MMAP 模式零拷贝，4 个队列深度足以避免丢帧）；
  - `--stream-skip=15`：前 15 帧正常出队并丢弃（让相机 ISP 的自动曝光 AE 与自动白平衡 AWB 充分稳定），不写入文件；
  - `--stream-count=1`：在跳过之后实际保存 1 帧（若只测稳定性可设为 `--stream-count=120` 并配 `--stream-to=/dev/null`）；
  - `--verbose`：逐帧打印内核 V4L2 硬件时间戳 `ts: <秒>.<微秒>`，双路同时抓取时将两路 `ts` 相减乘以 `1e6` 即得到精确的微秒级帧同步偏差（`skew_us`）。

**原始 UYVY 转 PNG 与字节序校验原理**：
```python
# 每 4 字节对应水平相邻的 2 个像素：[b0=U, b1=Y0, b2=V, b3=Y1]
arr = np.frombuffer(raw, dtype=np.uint8).reshape(1080, 1920 // 2, 4)
# 校验字节序：标准 UYVY 中 b0/b2（色度 U/V）均值应接近 128 且标准差很小，b1/b3（亮度 Y0/Y1）动态范围宽（0..255）
# 按 BT.601 Full-Range 公式还原 RGB（因实测 AR0233C ISP 亮度 Y 覆盖 0..255）：
#   R = clip(Y + 1.402 * (V - 128), 0, 255)
#   G = clip(Y - 0.344136 * (U - 128) - 0.714136 * (V - 128), 0, 255)
#   B = clip(Y + 1.772 * (U - 128), 0, 255)
```

```bash
sudo dmesg | grep -Ei 'ar0233|nvcsi|capture-vi|corr_err|uncorr_err' | tail -n 30
```

- **排查要点**：正常采集应**无任何新增 `corr_err`（短帧/可恢复错误）或 `uncorr_err`（超时/不可恢复错误）**；若出现 `err_data 131072` 即 `BIT(17)` 短帧标志，需配合下面的 `rtcpu` trace 查具体行数。

---

### 6.6 首帧短帧回归测试与 `tegra_rtcpu` Trace

```bash
sudo python3 /home/orin/test/gmsl/firstframe_cycles.py /dev/video0 10 8
```

- **参数与作用**：对 `/dev/video0` 自动执行 **10 轮**“冷开流采 **8 帧** → 停流休眠”循环。脚本会在开始前保存并配置 `tegra_rtcpu` trace 与 `camrtc/log-level`，每轮通过 `/sys/kernel/tracing/trace_marker` 写入 `FFC BEGIN/END` 边界标记，结束后解析每轮首帧事件表（`first_end_tag`、`lines`、`fs->sof`、`sof->end`、`fs1->fs2`、`corr_err+`），并在 `finally` 中自动恢复所有内核 trace 设置。

**手动开启 `tegra_rtcpu` 纳秒级 Trace 各行详解**：
```bash
sudo sh -c '
echo 0 > /sys/kernel/tracing/tracing_on             # 1. 先暂停记录，避免配置期间写入杂乱事件
echo 32768 > /sys/kernel/tracing/buffer_size_kb     # 2. 将每核环形缓冲扩至 32 MB，防止高频 VI 事件覆盖冲掉首帧
echo "" > /sys/kernel/tracing/trace                 # 3. 清空历史 trace 缓冲
echo 1 > /sys/kernel/tracing/events/tegra_rtcpu/enable  # 4. 仅打开 tegra_rtcpu 相机协处理器事件源
echo 3 > /sys/kernel/debug/camrtc/log-level         # 5. 将 RCE 固件日志等级从默认 2 升至 3，才会输出详细 VI notify 事件
echo 1 > /sys/kernel/tracing/tracing_on             # 6. 开始录制
'
```
- **为什么采集结束后必须恢复 `tracing_on=0` 和 `log-level=2`**：RCE 等级 3 + `tegra_rtcpu` trace 会在每帧产生大量 IVC 消息和内存拷贝，长期开着会增加 RCE 负载与内核内存占用；务必用完关闭。
- **过滤关键字说明**：
  - `tag:FS `：帧起始短包；
  - `CHANSEL_PXL_SOF` / `CHANSEL_PXL_EOF`：首行与末行有效像素到达时刻；
  - `CHANSEL_SHORT_FRAME`：短帧异常（`data` 高 16 位即实收行数）；
  - `ATOMP_FRAME_DONE`：整帧完整落盘确认（正常每帧必有）。

---

### 6.7 补丁导出与离线验证（主机）

```bash
for f in Meta/camera/ar0233c/Makefile \
         Meta/camera/ar0233c/meta_ar0233c.c \
         Meta/camera/ar0233c/meta-ar0233c-dual-overlay.dts \
         Meta/camera/ar0233c/build.sh \
         Meta/camera/ar0233c/README.md; do
  git diff --no-index /dev/null "$f"
done > patch_meta/jp721-meta-ar0233c.patch

mkdir -p /tmp/patch_check && patch -p1 -d /tmp/patch_check -i "$PWD/patch_meta/jp721-meta-ar0233c.patch"
rm -rf /tmp/patch_check
```

- **`git diff --no-index /dev/null "$f"`**：因为 `JP721` 不是单一 Git 仓库，用 `--no-index` 对“空文件 `/dev/null` → 目标相对路径”生成标准 unified diff（注意必须在 `JP721` 目录下传相对路径，避免补丁头出现绝对路径 `b/home/ieit/...`）。
- **`patch -p1 -d /tmp/patch_check -i ...`**：`-p1` 剥离补丁头部的 `a/`、`b/` 一级前缀，`-d` 指定在干净临时目录试打补丁，再与原文件逐字节比对，确保补丁日后在全新 BSP 环境中可无错复用。

---

## 七、延伸阅读与工程索引

- 板端联调进展与命令速查清单：Meta/gmsl/README.md（`README.md`）
- 项目每日工作日志：Meta/工作日志.md（`工作日志.md`）
- AR0233C 驱动源码与编译说明：Meta/camera/ar0233c/meta_ar0233c.c（`camera/ar0233c/meta_ar0233c.c`）、Meta/camera/ar0233c/README.md（`camera/ar0233c/README.md`）
- 回归验证日志与实拍样例：首帧修复回归日志（`logs/meta_ar0233c_firstframe_fix_20261219.log`）、sync_mode=0/1 回归日志（`logs/meta_ar0233c_sync_mode_regression_20261219.log`）、全 8 路端口验收日志（`logs/meta_ar0233c_8ch_all_ports_20261221.log`）、sync_mode=2 外触发验收日志（`logs/meta_ar0233c_sync_mode2_trigger_20261222.log`）
- 预编译交付包（32G/64G 分目录）：`rootfs_files_meta_orin/README.md` · `patch_meta/jp721-meta-ar0233c.patch`
- 首帧多轮量化测试脚本：Meta/camera/ar0233c/tools/firstframe_cycles.py（`camera/ar0233c/tools/firstframe_cycles.py`）
- 载板原理图与 I²C 总线映射：`hardware/meta_agx_1209.pdf`、`hardware/I2C总线映射.md`
- MAX9296A 官方数据手册：`参考资料/MAX9296A DS_NEW190815.pdf`
