<img src="https://avatars.githubusercontent.com/u/53193414?s=200&v=4" alt="ImmortalWrt logo" width="160" height="160" align="right">

# ImmortalWrt for ZTE SR1010

本仓库基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 的
[v25.12.1](https://github.com/immortalwrt/immortalwrt/releases/tag/v25.12.1) 源进行适配，
专用于 **ZTE SR1010（星云 max，ZX279133 SoC）**。

感谢 [@fxfall](https://github.com/fxfall) 提交的一系列 PR，帮助完善星云 max 的 OpenWrt 固件；
也感谢 [@cnjn](https://github.com/cnjn) 的原始适配工作。

生成的是**原厂升级包格式**的可刷写镜像：同一个 `.bin` 既能在原厂网页、LuCI
“备份/升级固件”页面或 `zte-fwslot` 里安装，路由器里的原厂系统和 ImmortalWrt
可以互相切换（固件分两个槽位，原厂 U-Boot 启动序列号最大的有效槽位）。

- 架构：ARM64
- SoC：ZTE ZX279133
- 设备：ZTE/ZXSLC SR1010
- 内核：Linux 7.3（外部内核树）

> 本仓库是面向 SR1010 的设备适配分支，不是 ImmortalWrt 官方仓库。
> ImmortalWrt 的通用文档、软件包和其他设备支持请参考
> [ImmortalWrt 原项目](https://github.com/immortalwrt/immortalwrt)。

## 当前固件

| 项 | 值 |
| --- | --- |
| 文件名 | `immortalwrt-zte-zx279133-zte_zxslc-sr1010-squashfs-sysupgrade.bin` |
| 大小 | 22.24 MiB（23,319,662 字节） |
| sha256 | `32dccad7408f97e8e2b002a8f6356f4f13fbdd6b191f4948f5a445ff42bca3bf` |
| 默认 LAN | `10.0.0.10/24` |
| 默认 WiFi | SSID `ZTE`，WPA2/WPA3 混合（`sae-mixed`），密码 `12345678` |
| 默认 DHCP | 起始 `.21`，数量 180（到 `.200`），租约 2 小时 |
| 默认主题 | Bootstrap（唯一主题） |
| 代理 | 无（honk / dae / FlowProxy 均已移除，代理交给旁路设备） |

| 类别 | 内容 | 状态 |
| --- | --- | --- |
| **网络** | 默认 LAN `10.0.0.10/24`，IPv6，硬件流量卸载 | ✅ |
| **WiFi** | `ZTE` / WPA2/WPA3 混合（`sae-mixed`） / `12345678` | ✅ |
| **DHCP** | 起始 `.21`，数量 180，租约 2 小时 | ✅ |
| **主题** | Bootstrap（唯一） | ✅ |
| **VPN** | WireGuard（`wireguard-tools`、`kmod-wireguard`、`luci-proto-wireguard`） | ✅ |
| **组播** | ZTE IPTV 套件（`luci-app-zte-iptv` + `zte-iptv-omcproxy` + `zte-iptv-msd`） | ✅ 已实机验证 |
| **组网** | ZMesh 控制器（`zmeshd` + `zmeshd-ir` + `zmesh-ctl` + `luci-app-zmesh`，无 Wi-Fi 的有线控制器） | ✅ 已实机验证 |
| **多 WAN** | `mwan3` 负载均衡/故障切换（兼容硬件卸载，WAN 状态变化时自动清理旧流）、`luci-app-syncdial` 单线多拨 | ✅ 已实机验证 |
| **存储共享** | `ksmbd`（SMB）+ `wsdd2`、USB 存储 | ✅ |
| **其他** | DDNS、UPnP、WOL、流量统计、`luci-app-zte-fwslot`、ttyd、tmux、rsync、dig、iftop、nload、htop | ✅ |
| **已移除** | ZeroTier、dae、honk、FlowProxy（代理分流）、LXC、fwupdate、Argon/AeroWRT/Design 主题、`v2ray-geoip`/`v2ray-geosite` | ❌ |

内核仍保留 honk / eBPF 代理所需的能力（`FUNCTION_TRACER`、BTF、`NFT_QUEUE`、
`NETFILTER_NETLINK_QUEUE`、`INET_DIAG`、veth），方便以后把本机当旁路使用。

## ZMesh / ZTE IPTV 移植

2026-12-28 从 `ZTE-G7615AV5` 移植；2026-12-29 修复默认 WiFi 的 zmesh 字段：

- **组网**：移除旧 `zte-mesh` / `zte-mesh-launcher` / `luci-app-zte-mesh` 和 `zte_mesh` feed；
  改为 `zmesh` 控制器（`zmeshd` 1.1.0-r42、`zmeshd-ir`、`zmesh-ctl` 1.1.0-r42、
  `luci-app-zmesh` 1.1.0-r30）。本仓库 config 未包含 Wi-Fi 驱动/射频包，
  SR1010 没有本机射频，只能作为有线控制器；2026-12-29 起首启脚本默认
  `zmesh.global.role='master'`，从旧 zte-mesh 升级时也会按旧 `zte_mesh.main.mesh_role` 迁移。
- **默认 WiFi**：`98-sr1010-defaults` 改为写 `zmesh.global.ssid/ssid_5g/passphrase/passphrase_5g`（`ZTE` / `12345678`，`sae-mixed`）；`90-zmesh-migrate` 兼容旧 `zte_mesh.main.wifi_24g_* / wifi_5g_*`，带旧配置升级也会迁移；并迁移旧 `zte_mesh.main.mesh_role`（`master` 保留为 `master`）。旧 `zte_mesh.main.wifi_dual_band_sync` 会映射为 `zmesh.global.smart_connect`；首启默认 `smart_connect='1'`（双频合一）。
- **已移除 ZeroTier**：从 config 去掉 `zerotier` / `luci-app-zerotier` 选择。
- **无线回程包**：已编入 `zmesh-backhaul` 1.0.0-r4（满足 LuCI 安装检查）；SR1010 无射频，不能做无线回程，只是消除“未安装软件包”提示。
- **IPTV**：从 G7615AV5 移植 `luci-app-zte-iptv` 2.0.0-r21、`zte-iptv-omcproxy` 1.0.0-r8、
  `zte-iptv-msd` 1.0.0-r7；移除旧的通用 `omcproxy` / `rtp2httpd` / `mcfast` 配置选择。
- **构建**：`make -j12` 通过（含 `linux-atm` 7.3 头文件兼容补丁，仅编 `libatm`）。
  生成 `immortalwrt-zte-zx279133-zte_zxslc-sr1010-squashfs-sysupgrade.bin`，
  sha256 `32dccad7408f97e8e2b002a8f6356f4f13fbdd6b191f4948f5a445ff42bca3bf`。
  最新的 `884fcac` 镜像编译通过；实机验证的是上一版 `r0-871a726`（尚未包含
  `zmesh-backhaul` 包）。
- **实机状态（2026-12-29）**：`r0-871a726` 上 3 个节点全部在线——两台 G1615（有线回程，
  2.4G/5G SSID 均为 `ZTE`）和一台 ZXSLC SR6110。两台 G1615 首次接入需要在 zmesh 页面
  “允许加入”（`wps_gate_1905=1`）；原厂 SR6110 需要在**它自己的原厂后台打开 Mesh 兼容模式**
  才能被 zmesh 识别，zmesh 本身保持 `arch_mode=zmesh_hybrid`。`enrolled` 名单在
  `/etc/zmesh/enrolled`，保留配置升级/重启后保留。
## 默认设置

- LuCI：<http://10.0.0.10/>，用户名 `root`，默认密码为空
- WiFi（zmesh 下发给下游节点；星云 MAX 本机无射频）：`ZTE`，WPA2/WPA3 混合，密码 `12345678`（2.4G/5G 同名）
- DHCP：`10.0.0.21` – `10.0.0.200`，租约 2 小时
- 主题：Bootstrap
- 状态灯：WAN 能上网时为白色，否则红色；插口旁的灯跟随各端口连接状态

以上默认值写在只读固件层（`/etc/uci-defaults/98-sr1010-defaults` 与
`wifi-scripts` 的生成脚本），**首次启动和恢复出厂设置时自动应用**；普通重启不会覆盖
已经改过的配置。

## 从源码构建

```sh
git clone --branch master https://github.com/xiealon/ZTE-SR1010
cd ZTE-SR1010

./scripts/feeds update -a
./scripts/feeds install -a

make -j$(nproc)
```

产物位于 `bin/targets/zte/zx279133/`，其中 `*-squashfs-sysupgrade.bin` 就是原厂格式升级包。

构建环境备忘（Ubuntu 26.04 + gcc 15 实测）：

- `tools/tar`：`you should not run configure as root` → 加 `FORCE_UNSAFE_CONFIGURE=1`
- `linux-atm`：`linux/atmsvc.h: No such file` → 先跑 `scripts/prepare-atm-headers.sh`
- `libbpf`：`unknown type name '__u128'` → 仓库已带 `package/libs/libbpf/patches/100-u128-types.patch`
- `mcfast`：`opt-21-not-found` → 主机装 `llvm-21`
- `package/install`：`find: The relative path ... is insecure` → WSL 里去掉 Windows 的 PATH，
  `export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`

## 刷机与切换

- 原厂网页“升级”、LuCI“系统 → 备份/升级固件”或 `sysupgrade`：写入非运行槽位并重启进入
- LuCI“系统 → 固件槽位”或 `zte-fwslot switch`：让另一个槽位成为下次启动（例如回到原厂系统）
- 从原厂系统回到 ImmortalWrt：在原厂网页里再刷一次镜像。**不要用原厂的 `fw_flashing -v switch`**
- 复位键：短按重启，按住 5 秒恢复出厂设置

如果设备上的代理/插件把网络弄坏、LuCI 和 SSH 都进不去，用 failsafe：

1. 断电，按住 reset 上电，指示灯快闪后松开
2. 网线接 LAN 口，电脑设静态 `192.168.1.2/24`、网关 `192.168.1.1`
3. `ssh root@192.168.1.1`（无密码）→ `mount_root`
4. `scp ZTE-SR1010.BIN root@192.168.1.1:/tmp/fw.bin`
5. `sysupgrade -n /tmp/fw.bin`（`-n` 不保留配置）

## 中兴组网注意

组网的 `ns-run` 会检查 `/sys/module/veth`，所以 **veth 必须保持为可加载模块（`=m`）**。
如果把它编进内核，该路径消失，控制器会以 `private-service-network errno=2` 反复重启。

## 网络性能

设备上实测：

- 板子接收（多条 TCP 流）：2.5G 的 LAN 口约 2.2G，两个接收队列都在工作
- 硬件流量卸载接管的路由/NAT 流量几乎不占 CPU：主 WAN 单向上行 2.35G、下行 1.93G
  （下行受测试机 USB 网卡限制），双向 2335/1880 Mbit/s
- 路由器自己发出的 TCP：单流约 1.4G，四流约 1.9G，两个核都满
- 不能硬件卸载的流量（代理等）走 CPU 路径

### 多 WAN 与硬件卸载

`98-sr1010-defaults` 在首启时默认打开 `firewall.flow_offloading='1'` 和
`flow_offloading_hw='1'`，三层路由/NAT 由 `kmod-zte-fnoffload` 卸载。

`mwan3` 用 fwmark / conntrack mark 为每条连接选择出口；已经进入 flowtable 的连接不会重新经过
mwan3 的策略路由，所以 WAN 断开或恢复后，旧连接会继续留在原出口。仓库的
`target/linux/zte/zx279133/base-files/etc/mwan3.user` 会在 mwan3 的 `connected` 和
`disconnected` 事件执行：

```sh
/usr/sbin/conntrack -F
```

清空 conntrack 后，关联的 flowtable / fnoffload 硬件表项也会被移除。新连接重新经过 mwan3
选路，再进入硬件卸载。已实机验证 `wan_wanb` 主备切换，以及 `balanced` 双线同时分流时断开并恢复
一条 WAN：两种策略下，已建立的连接均走硬件卸载，切换/恢复后的新连接会按当前策略选路。

注意：`conntrack -F` 会清空所有连接跟踪，WAN 状态变化时现有连接会重建（包括另一条 WAN
上的连接）；钩子只在 `connected` / `disconnected` 事件执行，不处理普通的 `ifup` / `ifdown`。
`nft flush flowtable` 在当前 nft 版本不可用，`/proc/net/nf_conntrack` 也是只读的，别用它们清表。

## 内存启动（initramfs）

调试时可以改用只在内存中运行的镜像，不会改动闪存：

```text
immortalwrt-zte-zx279133-zte_zxslc-sr1010-initramfs.itb
bootm 0x88000000
```

内核和设备树的 load/entry 地址为 `0x80200000`；串口 `115200n8`，LAN 口为
`lan1`–`lan4`，WAN 为 `eth0`，LAN 地址同样是 `10.0.0.10`。

## 注意事项

initramfs 镜像仅在 RAM 中运行，重启后修改会丢失，不要当作可刷写的镜像使用。
已实机验证：补丁后的 U-Boot 启动、网口、LuCI、从原厂网页安装、`zte-fwslot switch`
切换到原厂系统、硬件流量卸载。

## License

本项目沿用 ImmortalWrt 的 [GPL-2.0-only](https://spdx.org/licenses/GPL-2.0-only.html) 许可证。
原始项目及其贡献者的版权归各自所有。
