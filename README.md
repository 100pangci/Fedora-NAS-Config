# Fedora-NAS Config

<a name="project-top"></a>

<p align="center"><img src=".github/readme-banner.svg" width="100%" alt="Fedora Server / NAS — Notes from a home server"></p>

<p align="center"><a href="#guide-4">恢复用法</a> &nbsp; · &nbsp; <a href="#guide-1">目录结构</a> &nbsp; · &nbsp; <a href="#guide-2">月度自动维护</a></p>

Fedora Server 44 NAS（`fedora-nas`，内网 IP 已模糊为 192.168.x.x）的**全套配置快照**（脱敏版），供灾难恢复与日常维护参考。

配套维护手册（含恢复流程、故障排查、硬件记录）保存在个人笔记库：《Fedora Server 系统安装与维护手册》。

<a name="guide-1"></a>

## 目录结构

```
config/
├── dnf/
│   ├── dnf.conf                  # DNF 加速（max_parallel_downloads/fastestmirror）
│   └── yum.repos.d/              # 阿里云换源后的 fedora.repo / fedora-updates.repo
├── fstab/                        # 磁盘挂载表（XFS 全盘，UUID 直挂）
├── samba/smb.conf                # Samba 共享（仅 ywpc 可读写；VeraCrypt 卷以 Vault-1/Vault-2 指代）
├── containers/containers.conf    # Podman 引擎用户配置
├── firewalld/                    # 防火墙 zones + 自定义服务定义
│   ├── zones/                    # FedoraServer.xml（默认 zone）
│   └── services/                 # qBE/scrutiny/Syncthing/V2ray_proxy 等
├── crontab/
│   ├── root.txt                  # root crontab（每日 04:30 EFU 目录树扫描）
│   └── user.txt                  # 用户 crontab（每日 06:00 清理 OpenWebUI-Pure 60 天前的上传）
├── fedora-nas/                   # 月度自动维护配置
│   ├── update.conf.example       # 模板（真实文件 /etc/fedora-nas/update.conf 权限 600，含授权码不入库）
│   └── services.conf.example     # 健康检查名单（critical / optional / expected_stopped 分级）
└── systemd/
    ├── podman-restart.service   # 系统级：rootful 容器开机自启
    ├── upload-cleanup.{service,timer}    # 已停用（2026-10-12），清理的是已删除的原版 OpenWebUI 目录，仅作存档
    ├── v2rayn-web.service       # 宿主 v2rayN-Web 代理（用户级）
    └── fedora-nas-monthly-{precheck,upgrade,health}.{service,timer}  # 月度维护（最后一个周六/周日）
Podman/
├── Bili-Sync/ FluxDown/ Frpc/ Jellyfin/ Openlist/ Vnstat-ui/
├── OpenWebUI-Pure/              # 现役 Open WebUI（自建 fork，8080）；原版 OpenWebUI 目录已于 2026-10-29 删除
├── Netfrp/                      # SakuraFrp launcher（三方 frp 备选，长期未启动）
├── PeerBanHelper/ qBittorrent-Enhanced-Edition/ Scrutiny/ Syncthing/
├── Ubuntu-Xfce/                 # webtop 桌面 + 百度网盘/115（rootless；按需启动；启动自动装 App；不再承担代理）
├── LocalSend/                   # 自建镜像 ywpc05/localsend-cli（构建见独立仓库）
├── Minecraft/                   # MC 服务端 + Mefrp-MC 三方 frp（按需启动）
├── Terraria/                    # Terraria 服务端 + Mefrp-TR 三方 frp（按需启动）
└── Frpc/config/frpc.toml        # frp 隧道配置（token 已脱敏）
Tools/*.sh                       # 运维脚本（~/Tools）
Scripts/fedora_nas_maintenance.py # 月度维护主程序（预检查/升级/重启后健康检查，纯标准库）
Tools/install_monthly_maintenance.sh    # 幂等安装/重渲染 timer
Tools/uninstall_monthly_maintenance.sh  # 卸载（--purge 连配置状态日志）
Scripts/generate_efu_and_tree.py # 每日目录树/EFU 生成（~/Scripts）
```

> **firewalld 说明**：`config/firewalld/services/` 里保留了不少当前 zone 未引用的服务定义（DSH、qq-bridge、ArchiveBox、Antigravity-Manager、Jellyfin、CoAI、Mihomo、Sub2API、Sub-Store、changedetection、dufs、OpenClaw、LinuxServer 等），zone 里也保留了 minecraft/terraria/opencode/OpenAI_auth/NetFrp/Frpc 这些按需项。这是**刻意保留**——相关服务经常临时/按需启动，端口放行要随时可用，并非漏删的残留。
>
> 2026-10-12 起 ArchiveBox 与 Antigravity-Manager 已彻底删除（容器/镜像/目录），本仓库同步移除其 compose；2026-10-29 复核时同步收录现役 `OpenWebUI-Pure/` 与 `Netfrp/`，并移除同日删除的原版 `OpenWebUI/` 目录。

<a name="guide-2"></a>

## 月度自动维护（fedora-nas-monthly-*）

每月**最后一个周六 20:00** 预检查并发邮件；紧随其后的**周日 04:00** 执行 `dnf5 upgrade --refresh -y`，
仅在需要时重启；重启后自动健康检查并发送最终邮件（跨月场景如 10-31 → 11-01 视为同一窗口）。

- 主程序：[fedora_nas_maintenance.py](Scripts/fedora_nas_maintenance.py)。`status` 查看当前状态，`bootinfo` 检查启动项，`selftest` 验证日期窗口。`run --dry-run` 预演预检查和升级，`run --yes` 会实际升级并可能重启。
- 配置：`/etc/fedora-nas/update.conf`（600，唯一时间/SMTP/阈值来源；改时间后重跑安装脚本即可重渲染 timer）
- 名单：`/etc/fedora-nas/services.conf`（critical 才影响「服务异常」结论；optional 为警告；expected_stopped 为按需服务）
- 状态：`/var/lib/fedora-nas-update/`（重启不丢；结束后归档到 `history/`）；日志：`/var/log/fedora-nas-update/`
- 跳过下一次：`sudo python3 ~/Scripts/fedora_nas_maintenance.py skip`。生效前可用 `sudo python3 ~/Scripts/fedora_nas_maintenance.py unskip` 撤销。
- 与每日 `dnf5-automatic`（仅安全更新）互补，互不改动

两个日历定时器会在月末几天和次月月初的候选周末唤起脚本，实际维护窗口由脚本判断。健康检查定时器在开机约 3 分钟后触发。是否需要执行检查取决于维护状态。

### 单独检查容器更新

在运行 rootless Podman 的用户下执行 `bash Tools/check_container_updates.sh --dry-run` 预览。先核对脚本中的代理地址、排除名单和固定版本镜像。实际更新会检查已停止的容器，对需要更新的停止态服务使用 `--no-start` 重建。月度维护模板里的 `RUN_CONTAINER_UPDATE` 和 `CONTAINER_UPDATE_SCRIPT` 目前未被维护主程序读取，容器更新需单独安排。

## 脱敏说明

以下文件中的敏感值已替换为 `<REDACTED-...>` 占位符，恢复时需手动填入：

| 文件 | 脱敏项 |
|------|--------|
| `Podman/Frpc/config/frpc.toml` | frp 服务端 token |
| `Podman/Ubuntu-Xfce/docker-compose.yml` | webtop VNC 密码 |
| `Podman/Openlist/docker-compose.yml` | MySQL root 密码 |
| `Podman/OpenWebUI-Pure/docker-compose.yml` | WEBUI_SECRET_KEY |
| `Podman/Netfrp/docker-compose.yml` | SakuraFrp token / 隧道远程地址 |
| `Podman/Minecraft/Mefrp-MC/docker-compose.yml` | 三方 frp 令牌 |
| `Podman/Terraria/Mefrp-TR/docker-compose.yml` | 三方 frp 令牌 |
| `Podman/Terraria/Trlatest/config/serverconfig.txt` | 服务器密码 |
| `Tools/rar_background_archive.sh` / `_vn.sh` / `rar_background_unpacker.sh` | RAR 压缩密码 / SMB 账户密码 |
| `Tools/wakeup_pc.sh` | WoL 目标 MAC |

**不包含**（敏感或未改动，仅本地保管）：

- `/etc/fedora-nas/update.conf`（月度维护真实配置，含 163 SMTP 授权码；仓库只提供 `.example`）
- `~/.ssh/authorized_keys`（SSH 公钥）
- `~/Podman/Ubuntu-Xfce/config/Software/v2rayN/`（订阅与代理配置；2026-09-28 起 webtop 不再跑代理，目录原样保留）
- `~/Podman/Ubuntu-Xfce/config/debs/`（百度网盘/115 及依赖的离线安装包，rootless webtop 启动时自动安装）
- `~/Podman/Terraria/Trlatest/config/` 中的世界文件 `*.wld` 与 `banlist.txt`（游戏数据）
- VeraCrypt 加密卷（挂载点不公开，仓库中以 `Vault-1`/`Vault-2` 指代）的密码
- `/etc/ssh/sshd_config`、`/etc/selinux/`（均为发行版默认，未做改动）
- 已弃用的 podman 代理 override.conf 备份（无需还原，见维护手册 3.2 节）
- 已移除：`localsend-update.{service,timer}`（镜像已发布 Docker Hub，更新走 `check_container_updates.sh`）

<a name="guide-4"></a>

## 恢复用法

```bash
git clone https://github.com/100pangci/Fedora-NAS-Config.git
cd Fedora-NAS-Config
```

对照《Fedora Server 系统安装与维护手册》Phase 2–7 逐项还原。先检查挂载点、属主及脱敏占位符，再启动对应服务。

### 安装月度维护（可选）

[安装脚本](Tools/install_monthly_maintenance.sh) 默认从 `/home/ywpc/Configs/Fedora` 读取模板。在其他位置克隆时显式传入 `REPO_DIR`。生成的 systemd 服务固定调用 `/home/ywpc/Scripts/fedora_nas_maintenance.py`，换用户部署时须同步调整生成器里的路径，仅设置 `MAINT_PY` 无法改变服务入口。下面的命令沿用快照中的用户和目录。

```bash
mkdir -p /home/ywpc/Scripts
sudo env REPO_DIR="$PWD" bash Tools/install_monthly_maintenance.sh
systemctl list-timers 'fedora-nas-monthly*' --all
sudo python3 /home/ywpc/Scripts/fedora_nas_maintenance.py selftest
sudo python3 /home/ywpc/Scripts/fedora_nas_maintenance.py precheck --dry-run
```

安装会启用三个定时器。首次安装仅在目标脚本缺失时复制主程序，生成配置时尝试从 Scrutiny 导入 SMTP。检查 `/etc/fedora-nas/update.conf` 和 `services.conf`，补全邮箱设置后再执行 `sudo python3 /home/ywpc/Scripts/fedora_nas_maintenance.py mail-test`。重跑安装脚本会重新生成单元，保留已有主程序和两份配置。

## 关联仓库

- **localsend-cli-container**：<https://github.com/100pangci/localsend-cli-container>（LocalSend CLI 自建镜像与构建发布流水线）

---

<p align="center"><a href="https://github.com/100pangci">100pangci</a> &nbsp; · &nbsp; <a href="#project-top">↑ Fedora-NAS-Config</a></p>
