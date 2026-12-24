# Fedora-NAS Config

Fedora Server 45 的脱敏配置快照，最近于 **2026-12-24** 核对。用于恢复部署和查阅运维配置。真实凭据、登录态、应用数据库、模型、媒体和本机运维档案均留在部署环境。恢复流程与硬件记录另见个人笔记库中的《Fedora Server 系统安装与维护手册》。

## 使用前先替换占位符

| 公开模板中的写法 | 恢复时的处理 |
|---|---|
| `nasuser`、`/home/nasuser` | 替换为本机普通账户及家目录。同步检查 Samba、cron、systemd、脚本、Compose 中的路径和 UID/GID |
| `192.168.x.x` | 按实际局域网地址修改。容器回环、通配监听地址和通用私网 CIDR 保留原义 |
| `UUID=<REDACTED-…>` | 通过 `lsblk -f` 或 `blkid` 逐个匹配系统盘、数据盘、缓存盘和按需接入的设备 |
| `Vault-1`、`Vault-2`、`Vaults/Backups` | 在 Samba、OpenList、`vc_manager.sh` 与归档目标中使用一致的本机路径。核对每个挂载点的文件系统及设备号 |
| `<REDACTED-…>`、`<your-…>` | 在本机填入对应的密码、SMTP 授权码、密钥、MAC、隧道地址、令牌、隧道 ID 或世界文件名。勿提交回填后的文件 |

先把所需文件复制到本机部署目录，再替换占位符。模板中的硬件参数、路径和服务端口依赖具体部署环境，不宜整仓覆盖系统目录。

## 目录与配置来源

| 路径 | 内容 |
|---|---|
| `config/dnf/` | `dnf.conf`、`automatic.conf`、Fedora 45 的软件源与 par2cmdline-turbo COPR |
| `config/fstab/`、`config/samba/` | 挂载表和 8 个 Samba 共享。数据盘与缓存盘使用 XFS |
| `config/containers/`、`config/zsh/` | 用户级 Podman 配置、zsh 别名和终端主题 |
| `config/firewalld/` | 历史永久 zone 与自定义服务定义，核对范围见下文 |
| `config/crontab/` | root 的每日目录索引和用户的 Open WebUI Pure 上传清理 |
| `config/systemd/` | 月度维护单元、自动安全更新定时器覆盖项、Podman 启动服务和用户级代理服务 |
| `config/fedora-nas/` | 月度维护与服务名单的示例。受权限限制，未读取本机的正式配置 |
| `config/intel-undervolt.conf` | 本机 CPU 和 Cache 的降压配置。数值只在原机器上验证过，其他硬件请单独验证 |
| `Podman/` | 各项目的 Compose 模板和少量可公开的配套配置 |
| `Scripts/`、`Tools/` | 月度维护、目录索引、容器更新、分卷备份、校验恢复和挂载脚本 |

Fedora 45 的 `fedora`、`updates`、`fedora-cisco-openh264` 由 `/usr/share/dnf5/repos.d/` 提供，对应快照在 `config/dnf/repos.d/`。发行版源使用 Metalink。恢复时优先使用发行版自带文件，避免在 `/etc/yum.repos.d/` 重复定义同名源。后者只另收录启用的 `par2cmdline-turbo.repo`。旧的 `.backup` 和 `.rpmsave` 不参与加载。

## 服务与端口

核对时 rootless Podman 有 **25 个容器，19 个运行、4 个 Exited、2 个 Created**。服务配置与当时的运行状态分开记录。用户级与系统级 `podman-restart.service` 均已启用，按容器重启策略生效。

| 项目 | 端口和部署要点 |
|---|---|
| [TeleVault](Podman/TeleVault/README.md) | 三个容器运行。`ui-forward` 发布 8090，主应用只连接 internal 网络，独立 v2rayn 的 5080/10808 不发布到宿主。归档父目录使用 `rslave`，**切勿加 `:z` 或 `:Z`** |
| OpenList | 5244，主应用使用 SQLite。保留 MySQL 8.0 与 Meilisearch v1.47.0 容器 |
| Open WebUI Pure、FluxDown、Bili-Sync | 分别为 8080、17800、12345。Pure 使用自建 `main` 镜像 |
| Syncthing、qBittorrent EE、PeerBanHelper、LocalSend、vnstat | Web/传输入口包括 8384/22000、7474/6881、9898、53317、8685 |
| Frpc、Netfrp | 两个独立项目。SakuraFrp launcher 监听 7102。frpc 模板保留已核对的转发关系，部署前检查下文两条历史映射 |
| Magpie | host 网络，网关 3425、Web UI 3430。挂载选定的 Claude Code/OpenCode 配置、会话及宿主 CLI，仓库仅包含挂载配置 |
| SnowLuma、MaiBot、Ollama | SnowLuma 已退出，MaiBot 与 Ollama 为 Created。启动后 OneBot 绑定回环 3000/3001，SnowLuma 使用 5099/6081、`SYS_PTRACE` 和 `seccomp=unconfined`。MaiBot WebUI 为 8001，本地 embedding 用回环 11434 |
| Ubuntu-Xfce | 按需启动，核对时已退出。宿主 **3010/3011** 对应容器 3000/3001。网盘客户端使用本地离线安装包 |
| Minecraft、Terraria | 游戏服务和各自的 Mefrp 共四个容器，按需启动；核对时 Terraria 与 Mefrp-TR 运行（7777 已监听），Minecraft 与 Mefrp-MC 已退出 |
| Scrutiny | rootful 部署，8088 Web/API 与 8086 InfluxDB 响应正常。仅复核进程、配置与 HTTP 响应，未以 root 枚举全部容器 |

**转发与防火墙**

- `Podman/Frpc/config/frpc.toml` 保留实机 11 条映射。`LinuxServer-Desktop` 仍将远端 3000 转到本机 3001，启动 SnowLuma 后会指向 OneBot WS。webtop 已迁到 3010/3011。`Jellyfin` 仍指向 8096，对应部署已移除。核对时 3001 和 8096 均无监听。恢复前核实这两条映射的意图。
- `config/firewalld/services/` 中的现役、按需及退役服务定义**全部保留，不要清理**。`JoyCode` 为临时项，仅保留 zone 中既有引用。`QQ` 定义为 TCP 6081。
- 12-24 复核默认和活动 zone 为 `FedoraServer`，运行时接口为 `bridge0`、`enp2s0`；`--list-all`、`--list-services` 仍被 polkit 拒绝。仓库沿用 **2026-11-08** 核实的永久配置快照（仅 `bridge0`，34 项服务，启用 forward 和 masquerade）。`Ubuntu-Xfce.xml` 中的 3001 属历史定义。3010/3011 和 8090 当前是否放行需独立核对。

## 维护与恢复

- **每天**由 root cron 在 04:30 执行 `Scripts/generate_efu_and_tree.py`；核对时 12-24 04:30 正常结束（约 8 秒）。用户 cron 在 06:00 清理 Pure 上传目录中符合 `-mtime +60` 的文件。`upload-cleanup.{service,timer}` 指向已退役的旧目录，保留备案，timer 已禁用。
- `dnf5-automatic` 每日 06:00 起随机延迟最多一小时，仅自动下载和安装安全更新。覆盖文件在 `config/systemd/dnf5-automatic.timer.d/time.conf`。
- **每月最后一个周六 20:00** 预检查，次日 04:00 升级，需要时重启并在开机后做健康检查、发邮件。2026-11-28 至 11-29 窗口已完成，健康检查通过。下次窗口为 2026-12-26 20:00 至 12-27 04:00。
- `config/fedora-nas/*.example` 供本机生成 `/etc/fedora-nas/update.conf` 与 `services.conf` 时参考。正式邮件配置权限 0600。服务清单示例含 TeleVault，程序会合并内置默认项。状态与日志分别位于 `/var/lib/fedora-nas-update/`、`/var/log/fedora-nas-update/`。
- `Tools/check_container_updates.sh --dry-run` 可预演镜像更新。排除 `mc-fabric-server`，锁定 Meilisearch v1.47.0、MySQL 8.0 系列和 SnowLuma `latest`。停止态项目可用 `--no-start` 重建。

在本机还原路径、账户和凭据后，可按需安装并检查月度维护。

```bash
sudo bash ~/Tools/install_monthly_maintenance.sh
sudo python3 ~/Scripts/fedora_nas_maintenance.py selftest
sudo python3 ~/Scripts/fedora_nas_maintenance.py status
systemctl list-timers 'fedora-nas-monthly*'
```

## 发布边界

- `Podman/LocalSend/.env.example` 只提供接收目录。部署时按需复制为本机 `.env`，否则 Compose 默认将 `./downloads` 映射到 `/downloads`。
- `Podman/TeleVault/` 只收录 `compose.yaml`、`.env.example` 和部署说明。真实 `.env`、`secrets/`、`data/`、代理数据卷、暂存与归档文件均不发布。
- Magpie 密钥及配置、MaiBot 数据、QQ 登录态、Ollama 模型、网盘安装包、代理订阅、Terraria 世界和封禁列表均留在本机。
- frp 凭据和地址、数据库及 webtop 密码、WebUI 密钥、RAR/SMB 密码、WoL MAC、SMTP 配置和卷名均需在本机恢复。不要上传 `AGENTS.md`、SSH 授权文件、真实挂载清单或未脱敏的运行日志。

关联项目包括 [TeleVault](https://github.com/100pangci/TeleVault) 和 [LocalSend CLI 容器](https://github.com/100pangci/localsend-cli-container)。
