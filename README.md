# PonWrt (AN7581) 固件自动编译

本仓库是 **Airoha AN7581 / AN7583** 平台的 PonWrt 固件自动化编译与发布仓库。采用「仅存配置 + 编译时浅克隆上游」架构，不整仓 fork 上游源码。

## 项目上游

| 项 | 值 |
|---|---|
| 上游源码 | [pbs05/ponwrt](https://github.com/pbs05/ponwrt) 的 `master` 分支（ImmortalWrt 系，Airoha PON 平台） |
| 编译检出 | `git clone --depth=1 -b master https://github.com/pbs05/ponwrt.git ponwrt` |
| 附加 feed | `pbs05/openwrt-pon-drivers`、`pbs05/openwrt-pon-userspace`（由上游 `feeds.conf.default` 定义） |
| packages feed 固定 | `immortalwrt/packages` 固定到 `54a8cd9fc5496dc330ee8c080c486e6cb498d229`（通过 `feeds.conf.default` 的 `^commit` 语法浅抓取）。原因：上游 `3a9f8b5` 删除了 `lang/rust/rust-package.mk`，而 `openwrt-pon-userspace` 的 `airoha-ponctl` / `airoha-pon-daemons` 仍依赖该文件 |

## 仓库结构

| 路径 | 用途 |
|---|---|
| `configs/an7581.config` | AN7581 主配置 |
| `configs/an7583.config` | AN7583 配置（备用） |
| `configs/release.config` | 发布版增量包配置（通过 `scripts/kconfig.pl +` 叠加到 `an7581.config`） |
| `package/utils/fwupdate/` | 从 ZWRT 移植的单槽位在线升级包 |
| `.github/workflows/an7581.yml` | 定时检查、编译、发布与清理 |

## 构建与发布规则

- **定时**：`cron: '17 18 * * *'` = UTC 18:17 = 北京 02:17（非整点错峰）。`check` job 比对 `pbs05/ponwrt@master` 最新 7 位 SHA 与最近 release body 中的 `Source`；无新提交则跳过。因本仓库 release 全部为 prerelease，`/releases/latest` 会 404，故改用 `/releases?per_page=1` 取第一条。
- **手动触发**（`workflow_dispatch`）：`tag`（留空按日期自动生成）、`prerelease`（默认 true）、`iptv`（`keep` / `enable` / `disable`，控制 `luci-app-iptv`）。
- **流程**：浅克隆上游 → 安装 feeds（含 packages 固定）→ 合并配置并注入 `CONFIG_VERSION_DIST="PonWrt"`、`CONFIG_VERSION_NUMBER`、上游短 SHA 到 `CONFIG_VERSION_CODE` → 关键配置 `require` 校验 → ccache/dl 缓存 → 编译（失败自动 `V=s` 单线程重试）→ 校验 `version.buildinfo` → 收集 `bin/targets/airoha/an7581/*.itb`、`<tag>-build.config`、`sha256sums` 并发布。
- **保留策略**：发布后按 `published_at` 倒序仅保留最新 **5 个** release 及其 tag。

## 在线升级（fwupdate）

`package/utils/fwupdate/` 移植自 ZWRT，**仅支持在线检查/下载/sysupgrade，不含 A/B 双槽位切换或回滚**（AN7581 镜像为 `.itb` FIT 单槽位覆盖 UBI）。

| 适配项 | 说明 |
|---|---|
| 版本比对 | 8 位构建日期 `YYYYMMDD`，与资产名前缀一致 |
| 镜像匹配 | `YYYYMMDD-ponwrt-airoha-an7581-<board>-squashfs-sysupgrade.itb`，从资产名提取 board token 精确比对（仅允许 `-usb-sfp` 变体） |
| Release | `allow_prerelease=1`（本仓库 release 均为 prerelease） |
| 仓库 | `hdyard2017/ponwrt` |
| 校验 | 升级前 `sysupgrade --test` + GitHub 资产 SHA-256 digest |

命令：`fwupdate status|check|download|verify|upgrade [-n]|ignore|daemon`。`daemon` 只做每日检查，不会自动刷机。

## 安全提示

单槽位覆盖升级无自动回滚，刷机前请备份 `/etc/config` 与设备校准分区；请勿公开上传原厂完整闪存备份（含 SN、MAC、LOID、宽带密码与校准私密信息）。
