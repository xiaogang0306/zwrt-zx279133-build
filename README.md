# ZWRT ZX279133 固件编译仓库

轻量编译配置仓库；不在仓库内保存 ZWRT 源码。GitHub Actions 每次 clone `fxfall/ZWRT@master` 后更新 feeds 再编译；仓库只保留这一条主线工作流。

## 机型矩阵

- `star_sg350h`：STAR SG350H，输出 sysupgrade 与 initramfs。
- `zte_f7615mv3`：ZTE F7615MV3，输出 sysupgrade 与 initramfs。

## 内置插件方向

### 代理与网络服务

- **Nikki Concord（nikkic，默认代理）**：由 `xiaogang0306/nikki-concord` 自编译的 ZX279133 aarch64 APK 在 CI 中解包进固件 rootfs（当前固定 `zx279133-r6` / `luci-app-nikki-concord-0.1.1-r6_aarch64_cortex-a53.apk`，下载后校验 sha256）。APK 自带 Concord 核心、LuCI 面板、`npu.sh`/`nikkic-npu`、`tailscale-guard.sh`、`geoip.metadb` 与 `lib/upgrade/keep.d/nikkic`；CI 另写入 `lib/upgrade/keep.d/nikkic-firmware` 保护 `/etc/config/nikkic`、profile/订阅/mixin/规则/缓存/cn-bypass 和 `/etc/crontabs/root`。保存配置升级固件后 UCI 配置、代理节点和规则保留，而 init/LuCI/核心二进制随新固件更新；首次启动由 `uci-defaults` 重新注册防火墙并确保服务启用（`/etc/rc.d/S99nikkic`）。
- **Prism-RS**：不进入固件 rootfs、不再作为默认代理；r115 tarball 仍作为独立 Release 产物保留，可选手动安装，旧配置由 `prism-rs` keep 规则保护。
- **Tailscale**：`tailscale` 与 `luci-app-tailscale-community`。
- **Lumen**：`luci-app-lumen`，用于 DDNS、ACME、反向代理和端口中继。
- 防火墙与透明代理运行时：`firewall4`、`nftables-json`、`iputils-arping`、`ucode-mod-fs`、`ucode-mod-ubus`。

### ZMesh

- `zmeshd-ir`、`zmeshd`、`zmesh-ctl`、`luci-app-zmesh`。
- `zmesh-agent`、`zmesh-mod-zte-oem`、`zmesh-mod-tplink-tpds`。

### KSMBD / SMB

- `kmod-fs-ksmbd`、`kmod-fs-netfs`、`kmod-fs-smbfs-common`。
- `ksmbd-server`、`ksmbd-hotplug`、`luci-app-ksmbd`。

### 外设、存储与局域网工具

- VirtualHere：`luci-app-virtualhere`、`luci-i18n-virtualhere-zh-cn`，服务器二进制由 CI 解包。
- QuarkDrive WebDAV：`luci-app-quarkdrive-webdav`、`luci-i18n-quarkdrive-webdav-zh-cn`；后端二进制不随固件打包。
- 隧道与存储 kmod：GRE、IPIP、SIT、VXLAN、NTFS3、exFAT、FUSE、loop、USB UAS。
- Wake-on-LAN：`luci-app-wol`、`etherwake`。
- HomeBox 局域网测速二进制由 CI 解包；`luci-app-homebox` 提供 LuCI 面板。

### TR-069 / CWMP

- `easycwmp`、`libmicroxml`、`luci-app-easycwmp`、`rpcd-mod-file`；本地包源码位于 `packages/`。

## nikkic 保留的运行依赖

来自 `luci-app-nikki-concord` APK 控制信息，两个机型配置中保留以下运行依赖（APK 本身由 CI 解包进 rootfs，不通过 feeds 构建）：

- `rpcd-mod-ucode`、`ucode-mod-uci`
- `ca-bundle`、`curl`、`yq`、`ip-full`、`jsonfilter`
- `kmod-inet-diag`、`kmod-nft-socket`、`kmod-nft-tproxy`、`kmod-tun`、`kmod-dummy`
- `firewall4`、`nftables-json` 同时供 Prism-RS 和防火墙使用
- `kmod-npu-tun` 为后续 NPU TUN 桥接预留

## F7615MV3 临时补丁

CI 在 clone master 后，把 F7615MV3 DTS 中 2.5G PHY 复位脚从 `gpio0.8` 改为真机验证可用的 `gpio1.0`；上游合入后可删除该步骤。

## 缓存

- `zwrt/.ccache`：ccache 编译缓存。
- `zwrt/dl`：源码下载包缓存。
- 首次冷编译需要生成缓存；第二次及以后增量编译依赖缓存命中。

## 重建范围

- 本次重建包含 ZWRT ZX279133 矩阵：`star_sg350h`、`zte_f7615mv3`。
- 仅保留 `.github/workflows/build-zwrt-zx279133.yml` 主线工作流（`fxfall/ZWRT@master`）；旧 `build-zwrt-zx279133-nnp.yml` 测试工作流已删除。
- AN7581 / PonWrt 仓库不推送、不触发、不清缓存。
- 固件默认内置自编译 nikkic；Prism-RS 仅保留为独立 rootfs tarball 可选安装，不进入固件 rootfs。
- 每个 Job 启动时 clone 最新 `fxfall/ZWRT@master` 并执行 `feeds update -a` / `feeds install -a`；编译完成后用 Release tag 或 build.log 中的源码 SHA 核对上游修复是否包含在内。
