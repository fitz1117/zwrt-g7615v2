# ZWRT 固件自动编译仓 — ZTE ZXHN G7615V2
按官方教程 [fxfall/ZWRT#269](https://github.com/fxfall/ZWRT/issues/269) 搭的自用编译仓，只放配置与工作流，不 Fork 源码。
- 固件源码：`fxfall/ZWRT` `next` 分支（ImmortalWrt 25.12 + Linux 7.3）
- 机型：`zte_g7615v2`（ZXHN G7615V2，ZX279133）
- 定位：**轻折腾均衡家用固件**，默认作为上级光猫/主路由下的无线 AP（LAN 为 DHCP 客户端，本机 DHCP/RA 关闭）；保留 Mesh 全套、主路由/PPPoE、原生 PON 与 FTTR 能力，可按需在 LuCI 里手动切换
- 内置：ZWRT 默认套件 + `luci-app-fwupdate` 在线更新（已预置本仓库地址与自动检查）+ Mesh 全套（ZMesh，默认不启用）+ OpenClash 代理 + 原生 PON 直连光纤（`zte-pon-tools`、`luci-app-zte-pon`）+ FTTR 下行组网（`zte-fttrd`、`luci-app-zte-fttr`、`zte-miniolt`）+ UPnP、WOL、DDNS(Cloudflare)、KSMBD SMB、DiskMan、zram、ttyd 网页终端、nlbwmon、vnstat2、环路保护、IPv6 MTU、只读诊断
- 保留 SSH（dropbear）与网页终端 `ttyd`；不含 iStore
## 触发编译
- **上游更新自动同步**：工作流每天北京时间 03:00（UTC 19:00）检查一次 `fxfall/ZWRT` 的 `next` 分支；如果上游提交相对最新 Release 有变化就自动编译并发布
- 修改 `configs/**` 并推送到 `main` 会立即触发（改工作流文件本身不会触发编译）
- 也可在仓库 **Actions** → **Build ZWRT Firmware** → **Run workflow** 手动触发
> GitHub Actions 的定时任务本身可能有几分钟延迟；上游更新到新 Release 通常还需要一次完整编译时间（首次约 45~90 分钟，之后约 15~25 分钟）。
首次编译约 45~90 分钟（建立 ccache 缓存），之后约 15~25 分钟。成功后进 **Releases** 下载：
- `zwrt-zte-zx279133-zte_g7615v2-r<run号>-<短哈希>.bin`：正式固件（在线更新用这个）
- `zwrt-zte-zx279133-zte_g7615v2-initramfs.itb`：内存引导 / 救砖
- `sha256sums`：校验值
## 在线更新（fwupdate）
首次刷机后默认已写入 `fwupdate.main.repo='fitz1117/zwrt-g7615v2'` 和 `fwupdate.main.auto_check='1'`，LuCI 的固件升级页可直接检测新版本；也可以 SSH 手动执行：
```sh
uci set fwupdate.main.repo='fitz1117/zwrt-g7615v2'
uci set fwupdate.main.auto_check='1'
uci commit fwupdate
/etc/init.d/fwupdate restart
fwupdate check
```
之后每次 Actions 发布新 Release，LuCI 的固件升级页会提示新版本，一键下载校验并升级。
> 注意：仓库必须是公开的，光猫匿名请求 GitHub API 才能读到 Releases；下载慢可在 `fwupdate.main.mirror` 配加速前缀。
## 默认网络模式（无线 AP）
首次启动由 `files/etc/uci-defaults/99-zwrt-ap-defaults` 将设备设置为上级光猫/主路由下的无线 AP：
- `lan1~lan4`、`fttr0` 桥接为 `br-lan`，`network.lan.proto=dhcp`，管理地址和默认网关由上级 DHCP 分配，**不写死 LAN IP**
- 关闭本机 DHCPv4、DHCPv6、RA、NDP，避免和上游 DHCP/RA 冲突；客户端 IPv4/IPv6 地址由上级设备直接下发
- 默认关闭 ZMesh 与 prplMesh 运行（`zmesh.global.enabled=0`、`prplmesh.config.enabled=0`），但保留全套软件包和开机自启服务；需要时在 LuCI 的 **Mesh Network** 页面开启
- 无线默认：2.4G `ZWRT-2.4G`（自动信道，HE40）、5G `ZWRT-5G`（信道 36，HE160），WPA2/WPA3 混合；默认密码为占位值 `zwrt12345678`，**首次刷机后请立即在 LuCI 修改**
- 上级光猫/主路由必须开启 DHCP；如果上游只是桥接、由别处拨号，本机默认不会自动 PPPoE，需要另配 WAN/PPPoE 或切回主路由模式
## 原生 PON / FTTR
- 原生 PON：G7615V2 配备多制式 10G PON（XG-PON/GPON/10G-EPON），固件已包含 `kmod-zte-npu-pon`、`zte-pon-tools`、`luci-app-zte-pon`，以及 `ppp`、`ppp-mod-pppoe`、`luci-proto-ppp`、`odhcp6c` 等基础拨号组件。刷入后可在 LuCI 光口页面配置 LOID/SN/MAC 完成注册，再按需要把光口作为 WAN 配置 PPPoE 或桥接
- FTTR 下行组网：G7615V2 的默认 profile 没有像 G7615AV5 那样自动带 `zte-fttrd`，本配置已显式补入 `zte-fttrd`、`luci-app-zte-fttr` 和可选的 `zte-miniolt`，用于 ZX279201 + UX3326 下行 mini-OLT 及从光猫管理；默认 AP 模式下 `fttr0` 属于 `br-lan`，若要用 FTTR 下行组网需在 LuCI 中切换到主路由/FTTR 模式
- 提醒：刷机前确认保留原厂校准分区，光口参数和校准数据不要擦写
## OpenClash
- 工作流在 `Add custom feeds / plugins` 中动态加入 `vernesong/OpenClash` 的 `master` 分支源码，编译时把 `luci-app-openclash` 和依赖（`dnsmasq-full`、`kmod-tun`、`kmod-nft-tproxy`、`ruby` 等）编进固件
- 插件本体已内置，**Clash/Mihomo 内核不预置**：首次进 LuCI 的 OpenClash 页面按 CPU 架构下载内核，再导入订阅/配置文件
- 不包含 iStore，也不包含 PassWall/HomeProxy 等其他代理栈，避免冲突
## 版本号规则
- 源码使用浅克隆 `git clone --depth=1 -b next`，不依赖完整提交历史
- 固件内 `DISTRIB_REVISION` 写入 `r<run号>-<上游短哈希>`，与 Release 资产文件名保持一致
- 每次触发编译（包括上游更新后自动编译）run 号都会递增，因此同一个上游提交重复手动编译也会生成新版本；若上游没有新提交，定时检查会跳过编译
