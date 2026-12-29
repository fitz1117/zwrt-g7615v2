# ZWRT 固件自动编译仓 — ZTE ZXHN G7615V2

按官方教程 [fxfall/ZWRT#269](https://github.com/fxfall/ZWRT/issues/269) 搭的自用编译仓，只放配置与工作流，不 Fork 源码。

- 固件源码：`fxfall/ZWRT` `next` 分支（ImmortalWrt 25.12 + Linux 7.3）
- 机型：`zte_g7615v2`（ZXHN G7615V2，ZX279133）
- 定位：日常家用主路由（默认 LAN 静态 `192.168.1.1`，开启 DHCP/RA；WAN/PPPoE 首次刷机后在 LuCI 里填账号密码）
- 内置：ZWRT 默认套件 + `luci-app-fwupdate` 在线更新 + Mesh 全套（ZMesh，默认 controller）+ OpenClash 代理 + UPnP、WOL、DDNS(Cloudflare)、KSMBD SMB、DiskMan、zram、ttyd、nlbwmon、vnstat2、环路保护、IPv6 MTU、只读诊断
- 不含 iStore

## 触发编译

- **上游更新自动同步**：工作流每 6 小时检查一次 `fxfall/ZWRT` 的 `next` 分支；如果上游提交相对最新 Release 有变化就自动编译并发布
- 修改 `configs/**` 并推送到 `main` 会立即触发（改工作流文件本身不会触发编译）
- 也可在仓库 **Actions** → **Build ZWRT Firmware** → **Run workflow** 手动触发

> GitHub Actions 的定时任务本身可能有几分钟延迟；上游更新到新 Release 通常还需要一次完整编译时间（首次约 45~90 分钟，之后约 15~25 分钟）。

首次编译约 45~90 分钟（建立 ccache 缓存），之后约 15~25 分钟。成功后进 **Releases** 下载：

- `zwrt-zte-zx279133-zte_g7615v2-r<run号>-<短哈希>.bin`：正式固件（在线更新用这个）
- `zwrt-zte-zx279133-zte_g7615v2-initramfs.itb`：内存引导 / 救砖
- `sha256sums`：校验值

## 在线更新（fwupdate）

光猫 SSH 或 LuCI 终端执行：

```sh
uci set fwupdate.main.repo='fitz1117/zwrt-g7615v2'
uci set fwupdate.main.auto_check='1'
uci commit fwupdate
/etc/init.d/fwupdate restart
fwupdate check
```

之后每次 Actions 发布新 Release，LuCI 的固件升级页会提示新版本，一键下载校验并升级。

> 注意：仓库必须是公开的，光猫匿名请求 GitHub API 才能读到 Releases；下载慢可在 `fwupdate.main.mirror` 配加速前缀。

## 默认网络模式（家用主路由）

首次启动由 `files/etc/uci-defaults/99-zwrt-main-defaults` 将设备设置为独立主路由：

- LAN 使用 `192.168.1.1/24` 静态地址，开启 DHCPv4、DHCPv6 和 RA 服务
- WAN/PPPoE 账号密码没有写死在仓库里：首次刷好后进 LuCI「网络 → 接口」把 WAN 改成 PPPoE 拨号（或按上游光猫方式改成 DHCP 客户端）
- 默认开启 ZMesh controller，Mesh 全套软件包保留；配对在 LuCI 的 **Mesh Network** 页面操作
- 无线默认：2.4G `ZWRT-2.4G`（自动信道，HE40）、5G `ZWRT-5G`（信道 36，HE160），WPA2/WPA3 混合；默认密码为占位值 `zwrt12345678`，**首次刷机后请立即在 LuCI 修改**
- 首次刷机后建议确认 LAN/WAN 角色与网线插口对应关系；如果是从旧的无线 AP 配置升级并勾选了保留配置，建议先备份再重置一次网络配置

## OpenClash

- 工作流在 `Add custom feeds / plugins` 中动态加入 `vernesong/OpenClash` 的 `master` 分支源码，编译时把 `luci-app-openclash` 和依赖（`dnsmasq-full`、`kmod-tun`、`kmod-nft-tproxy`、`ruby` 等）编进固件
- 插件本体已内置，**Clash/Mihomo 内核不预置**：首次进 LuCI 的 OpenClash 页面按 CPU 架构下载内核，再导入订阅/配置文件
- 不包含 iStore，也不包含 PassWall/HomeProxy 等其他代理栈，避免冲突

## 版本号规则

- 源码使用浅克隆 `git clone --depth=1 -b next`，不依赖完整提交历史
- 固件内 `DISTRIB_REVISION` 写入 `r<run号>-<上游短哈希>`，与 Release 资产文件名保持一致
- 每次触发编译（包括上游更新后自动编译）run 号都会递增，因此同一个上游提交重复手动编译也会生成新版本；若上游没有新提交，定时检查会跳过编译
