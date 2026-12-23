# Meta 载板适配学习指南

本专栏系统沉淀 **Meta Jetson AGX Orin（32GB / 64GB，JetPack 7.2.1 / L4T R39.2.1）** 及同期 **Meta Thor T5000（T264）** 载板在 BSP 适配、驱动调试与硬件联调过程中涉及的**底层原理、核心术语、经典硬软协同排障案例与详注测试命令**。

```{toctree}
:maxdepth: 2
:caption: 专题学习指南

01-bsp-pinmux-flash
02-gmsl2-camera-sync
03-network-pcie-wifi
04-thermal-fan-cpld
05-rtc-can-rs485-hdmi-usb
06-thor-t5000-porting
```

## 全板高频通用排查命令速查

```bash
# 1. 板端登录（优先 USB 虚拟网口 l4tbr0，其次有线口，串口兜底）
ssh orin@192.168.55.1
ssh orin@192.168.3.2
sudo minicom -D /dev/ttyUSB0 -b 115200

# 2. 一键核对平台身份、内核、镜像版本与根分区存储介质
tr '\0' '\n' < /proc/device-tree/model
uname -a
grep '^META_VERSION=' /etc/os-release
findmnt -no SOURCE,FSTYPE,SIZE /

# 3. 硬件枚举全景体检（PCIe / USB / I2C / 网卡 / 相机节点）
lspci -nnk
lsusb -t
i2cdetect -l
ip -br addr
ls -l /dev/video-ch* /dev/video-j* 2>/dev/null || v4l2-ctl --list-devices

# 4. 内核严重报错与失败服务快速筛查
sudo dmesg -l err,crit,alert,emerg
systemctl --failed
```

## 官方参考链接

- [NVIDIA Jetson Linux R39.2 Developer Guide](https://docs.nvidia.com/jetson/archives/r39.2/DeveloperGuide/index.html)
- [Devicetree Specification v0.4](https://github.com/devicetree-org/devicetree-specification/tree/v0.4)
- [Linux Kernel Devicetree 中文文档](https://www.kernel.org/doc/html/latest/translations/zh_CN/devicetree/usage-model.html)
