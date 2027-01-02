# ZWRT 固件自动编译仓 · ZTE ZXHN G7615V2

自用 ZWRT（ImmortalWrt 25.12）固件自动编译仓，只保存配置、默认设置和 GitHub Actions 工作流，不 Fork 上游源码。  
定位：**轻折腾、功能全面均衡的家用路由固件**，默认作为上级路由下的无线 AP，自动跟随上游更新，内置猫点饭（MaoFan）主题、TaskPlan 任务设置、网页文件管理、Aria2 下载，以及系统自带 ZTE SQM 硬件流控。

[下载最新固件](https://github.com/fitz1117/zwrt-g7615v2/releases/latest) · [查看编译记录](https://github.com/fitz1117/zwrt-g7615v2/actions) · [查看配置](https://github.com/fitz1117/zwrt-g7615v2/blob/main/configs/g7615v2.config)

## 固件概览

| 项目 | 说明 |
| --- | --- |
| 机型 | ZTE ZXHN G7615V2（ZX279133，arm64 / Cortex-A53×2） |
| 上游源码 | [`fxfall/ZWRT`](https://github.com/fxfall/ZWRT) `master` 分支 |
| 系统基线 | ImmortalWrt 25.12-SNAPSHOT + Linux 7.3 |
| 默认模式 | 上级光猫/主路由下的无线 AP：LAN 走 DHCP 客户端，关闭本机 DHCP/RA |
| 定位 | 家用轻折腾、功能全面均衡；内置 MaoFan 主题、TaskPlan、ZTE SQM、网页文件管理与 Aria2 |
| 界面主题 | MaoFan（猫点饭）主题 + 仪表盘，默认启用 |
| 文件管理 | `luci-app-filemanager` 网页文件管理器，配合 DiskMan/KSMBD 管理 USB 盘文件 |
| 定时任务 | TaskPlan：固定在 LuCI「服务 → 任务设置」，可定时重启、重启网络、重新拨号等（默认不启用任务） |
| 硬件流控 | 系统自带 ZTE SQM（`luci-app-zte-sqm` + `sqm-npu-policy`）：ZX279133 NPU 硬件队列、QoS、外部 OAF 规则库应用识别/限速/封堵/配额，位于「网络 → ZTE SQM」（默认关闭，不含第三方 OAF/EQoS 插件） |
| 下载 | Aria2 + AriaNg：位于 LuCI「服务 → Aria2」，HTTP/BT/磁力下载（默认不启用，需手动配置保存目录并开启） |
| 版本号 | `r<Actions run号>-<上游短哈希>` |

## 内置功能

| 分类 | 已内置内容 |
| --- | --- |
| 网络与 Mesh | ZMesh 全套（`zmeshd`、`zmesh-agent`、`zmesh-backhaul`、`zmesh-ctl`、`luci-app-zmesh` 等）、UPnP、WOL、DDNS（Cloudflare） |
| 光口与 FTTR | 原生 PON：`kmod-zte-npu-pon`、`zte-pon-tools`、`luci-app-zte-pon`、PPPoE 组件；FTTR：`zte-fttrd`、`luci-app-zte-fttr`、`zte-miniolt` |
| 代理 | OpenClash 插件本体及依赖（内核首次使用时按架构下载） |
| 界面主题 | MaoFan（猫点饭）主题与仪表盘（`luci-theme-maofan`、`luci-app-maofan`、`maofan-data`、`maofan-stun`）：设备流量统计、NAT 检测、浅色/深色和手机布局 |
| 硬件流控 | 系统自带 ZTE SQM：NPU 硬件上下行限速、智能优先级 Q0–Q7、L4S/ECN、每客户端 CIR/PIR、Autorate、外部 ZOAF `oaf.db` 应用识别与流量画像、按应用/终端硬件限速与封堵、客户端时段/流量/时长规则 |
| 文件管理 | 网页文件管理器 `luci-app-filemanager`：浏览、上传、下载、编辑、删除文件，配合 DiskMan 与 KSMBD 管理 USB 盘 |
| 下载 | Aria2（`luci-app-aria2`、`aria2`、`ariang`）：HTTP/BT/磁力下载与 AriaNg 网页管理；位于「服务 → Aria2」，默认不启用，需配置保存目录后手动开启 |
| 定时/开机任务 | TaskPlan（`luci-app-taskplan`）：固定在 LuCI「服务 → 任务设置」，预置定时重启、定时重启网络、重新拨号、释放内存、系统清理、开关 Wi-Fi、自定义脚本等；默认所有任务不启用 |
| 运维与终端 | SSH（dropbear）、网页终端 `ttyd`、固件在线更新 `fwupdate` |
| 家用服务 | KSMBD（SMB）、DiskMan（磁盘管理）、zRAM Swap |
| 流量统计 | `nlbwmon`（按设备） |
| 稳定性与诊断 | `luci-app-zte-sqm`、环路保护 `zte-loopd`、IPv6 MTU 修复、`zte-ops` 只读诊断 |

**不包含**：iStore 应用商店、运行数据统计（`luci-app-statistics`）、第三方 OAF 行为管理插件（`luci-app-oaf`）和 EQoS 限速（`luci-app-eqos`）；NAS 顶级菜单已去掉（Aria2 移到「服务」下）；PassWall、HomeProxy 等其他代理栈，避免功能重复和依赖冲突。

新增的网页文件管理、Aria2、TaskPlan 均已内置简体中文翻译；每次构建会自动校验中文翻译文件，并给 MaoFan 主题的翻译资源 URL 加上固件版本号，避免升级后浏览器继续使用旧缓存而显示英文。

## 默认配置

首次启动时由 [`99-zwrt-ap-defaults`](https://github.com/fitz1117/zwrt-g7615v2/blob/main/files/etc/uci-defaults/99-zwrt-ap-defaults) 写入以下默认值；软件包自带默认值也一并列出：

| 项目 | 默认值 |
| --- | --- |
| LAN | `br-lan`（`lan1~lan4` + `fttr0`）桥接，`proto=dhcp`，不写死 LAN IP |
| LAN IPv6 | 新增 `lan6`（`device '@lan'`、`proto='dhcpv6'`、`reqprefix='no'`），向上游 DHCPv6 请求 IPv6 地址 |
| DHCP / RA | 本机 DHCPv4、DHCPv6、RA、NDP 全部关闭，由上级路由统一分配地址 |
| 管理地址 | 从上级路由 DHCP 获取；可在上级路由的终端列表里查看 |
| Mesh | 软件包保留、服务保留，但默认关闭；需要时在 LuCI 的 **Mesh Network** 中开启 |
| 2.4G Wi-Fi | SSID `ZWRT-2.4G`，自动信道，HE40，WPA2/WPA3 混合 |
| 5G Wi-Fi | SSID `ZWRT-5G`，信道 36，HE160，WPA2/WPA3 混合 |
| Wi-Fi 默认密码 | `zwrt12345678`（**占位密码，首次刷机后请立即修改**） |
| LuCI 主题 | MaoFan（`/luci-static/maofan`），首次启动自动启用 |
| 定时/开机任务 | TaskPlan 已内置，位于「服务 → 任务设置」，默认不启用任何任务 |
| Aria2 下载 | 位于「服务 → Aria2」，服务默认关闭（`enabled=0`），不自动启动；需要时手动配置并启用 |
| ZTE SQM | 系统自带，位于「网络 → ZTE SQM」，默认关闭（`enabled=0`）；需要时选择 WAN 接口、填写上下行带宽并配置规则后启用 |
| 在线更新 | 已预置仓库 `fitz1117/zwrt-g7615v2`，开启自动检查 |

> 默认 AP 模式要求上级设备开启 DHCP。若要改成主路由/PPPoE，或使用 FTTR 下行组网，请先在 LuCI 中手动调整网络模式。

## 获取固件

进入 **Releases** 页面下载对应文件。每个 Release 页面会标明固件版本、上游基线、构建配置和刷哪个文件，并自动附上「更新日志」：上游 `master` 有变化时列出与上一版的提交对比，没有变化时也会说明。

> **Releases 只保留最新一版。** 新 Release 发布成功后会自动删除旧 Release 及对应 tag，旧版本不再保留历史记录；在线更新 `fwupdate` 仍从 Releases 拉取最新的固件资产和 SHA-256，不受影响。

| 文件 | 用途 |
| --- | --- |
| `zwrt-zte-zx279133-zte_g7615v2-r<run号>-<短哈希>.bin` | 正式 sysupgrade 固件，日常刷机和 `fwupdate` 在线更新都用这个 |
| `zwrt-zte-zx279133-zte_g7615v2-initramfs.itb` | 内存引导 / 首次刷机 / 救砖，不用于日常升级 |
| `zwrt-zte-zx279133-zte_g7615v2.manifest` | 固件内软件包清单 |
| `sha256sums` | 文件校验值 |

**刷机注意**

- 只刷 G7615V2 对应镜像，不要混用其他机型固件。
- 严禁擦写原厂校准分区、parameter tags、wlan、usercfg 等区域；刷机前先备份原厂分区。
- 首次刷机/救砖可参考上游教程 [fxfall/ZWRT#269](https://github.com/fxfall/ZWRT/issues/269)。

## 在线更新（fwupdate）

刷入后默认已配置本仓库地址和自动检查，可在 LuCI 的固件升级页检测并升级。也可以 SSH 手动配置或检查：

```sh
uci set fwupdate.main.repo='fitz1117/zwrt-g7615v2'
uci set fwupdate.main.auto_check='1'
uci commit fwupdate
/etc/init.d/fwupdate restart
fwupdate check
```

说明：

- 每次更新都是**完整固件**，不是增量补丁；可以跳过中间版本直接升到最新版。升级时保留配置，不要选择清空配置（`-n`）。
- 仓库必须保持公开，设备匿名访问 GitHub API 才能读取 Releases。
- 下载慢时可在 `fwupdate.main.mirror` 配置镜像加速前缀。

## 自动编译规则

| 触发方式 | 行为 |
| --- | --- |
| 上游同步（定时） | 每天北京时间 01:00（UTC 17:00）检查 `fxfall/ZWRT` 的 `master` 分支和 `configs/` + `files/` 配置指纹；上游或配置有变化才编译并发布新的 Release |
| 推送配置 | 修改 `configs/**` 并推送到 `main` 时立即触发 |
| 手动触发 | Actions → **Build ZWRT Firmware** → **Run workflow** |
| 并发策略 | 同一时间只保留一个正在运行的构建；01:00 定时检查不会取消正在跑的编译，会排队等它结束后再检查；推送配置和手动触发仍会取消同组旧任务 |
| Release 策略 | 只保留最新一个 Release（含对应 tag）：新 Release 发布成功后删除旧 Release 和旧 tag；构建失败或被取消时旧 Release 保持不变 |

- 修改 README、工作流文件本身不会触发编译；只有 `configs/**` 变化才会触发推送构建。
- 定时检查会比较上游提交和配置指纹；配置改动还没成功编进 Release（例如推送构建失败或被取消）时，下次 01:00 检查会自动补编。
- 主题源在构建时从 [`huladabang/luci-theme-maofan`](https://github.com/huladabang/luci-theme-maofan) 的 `main` 分支拉取；TaskPlan 源从 [`sirpdboy/luci-app-taskplan`](https://github.com/sirpdboy/luci-app-taskplan) 的 `main` 分支拉取；下一次固件构建会自动带入当时的最新版本。
- 每次构建会自动把 TaskPlan 菜单固定放到「服务 → 任务设置」，把 Aria2 菜单从 NAS 移到「服务 → Aria2」，补齐 TaskPlan 缺失的中文翻译，并给 MaoFan 主题的翻译资源 URL 加上固件版本号；构建结束还会校验新增插件的中文 `.lmo` 翻译文件确实进入固件。
- 网页文件管理、Aria2 使用默认 luci/packages 源，不额外引入第三方源。
- GitHub Actions 定时任务本身是尽力而为，可能延迟数小时；cron 设为每天北京时间 01:00（UTC 17:00），不保证精确到分钟。
- 首次编译（建立 ccache 缓存）约 45~90 分钟；后续约 15~25 分钟（新增 Aria2 等组件后首次会稍久）。
- 固件内 `DISTRIB_REVISION` 与 Release 文件名保持一致，便于 `fwupdate` 判断新版本。

## 使用提示

- **MaoFan 主题**：默认启用；如果更喜欢原版界面，可在 LuCI「系统 → 系统 → 语言和风格」切回 Bootstrap；主题与仪表盘已编译进固件，后续升级不会丢失。
- **ZTE SQM**：LuCI 菜单「网络 → ZTE SQM」，系统自带，默认关闭。它跑在 NPU 硬件上，支持上下行限速、Q0–Q7 智能优先级、L4S/ECN、每客户端 CIR/PIR、Autorate、按应用/终端硬件限速与封堵、客户端时段/流量/时长规则和流量画像；应用识别需要上传 ZOAF v2/v3 规则库 `oaf.db`（或手写 `custom_oaf.cfg`），自带规则数为 0。当前默认 AP 模式下没有传统 WAN，要让 SQM 生效可能需要选择实际上行接口/桥接口，或切到主路由模式后使用。
- **网页文件管理器**：LuCI 菜单「系统 → 文件管理」，可直接浏览、上传、下载、编辑和删除文件；建议只操作 `/mnt/...` 挂载目录与临时目录，修改 `/etc` 前先备份。
- **Aria2 下载**：LuCI 菜单「服务 → Aria2」，默认未启用（`enabled=0`）。使用前先在「配置」页把保存目录改到已挂载的 USB 盘（例如 `/mnt/sda1/aria2`），设置 RPC 密钥，再勾选启用并保存；附带 AriaNg 网页管理界面。不要把 RPC 端口映射到公网，BT 做种注意 USB 盘读写和发热。
- **任务设置（TaskPlan）**：固定位于 LuCI「服务 → 任务设置」，分为“定时执行任务”“开机启动任务”和“日志查看”页面；默认没有启用任何任务，按需勾选“启用”并设置时间/延迟后保存即可。预置功能包括重启、关机、重启网络、重启 WAN、断网重连、释放内存、系统清理、开关 Wi-Fi 和自定义脚本等。
- **OpenClash**：插件本体已内置，Clash/Mihomo 内核未预置；首次进入 OpenClash 页面后，按 `aarch64_cortex-a53` 架构下载内核，再导入订阅或配置。如果只是挂代理，保持默认 AP 模式即可，流量由上级路由转发。
- **原生 PON**：可在 LuCI 光口页面配置 LOID/SN/MAC 注册，再按需把光口配置为 WAN/PPPoE。不同批次 G7615V2 的 BOSA 型号可能不同，直连光纤前先确认校准数据完整。
- **FTTR**：默认 AP 模式下 `fttr0` 已加入 `br-lan`；要使用下行 mini-OLT 和从光猫管理，需在 LuCI 中切换到主路由/FTTR 模式。
- **管理密码与 Wi-Fi 密码**：首次刷机后请立即修改默认密码后再接入家庭网络。

## 目录结构

```text
.
├── configs/g7615v2.config                  # 固件包选择与编译配置
├── files/etc/uci-defaults/
│   └── 99-zwrt-ap-defaults                 # 首次启动默认设置：AP、DHCP、Wi-Fi、fwupdate、MaoFan 主题
├── .github/workflows/build-zwrt.yml        # 自动检查上游、编译、校验、发布 Release
└── README.md
```
