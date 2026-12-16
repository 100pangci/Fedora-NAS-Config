# TeleVault 部署模板

这份 [TeleVault](https://github.com/100pangci/TeleVault) 配置使用 rootless Podman。主应用和 `ui-forward` 使用相同的 `televault:edge` 镜像。`edge` 随构建更新，升级后应核对两个容器的镜像 ID。

| 服务 | 网络 | 用途 |
|---|---|---|
| `televault` | `televault-internal` | 处理任务，根文件系统只读，无宿主端口和默认外部路由 |
| `ui-forward` | internal + ingress | 只读根文件系统，将宿主 8090 固定转发至 `televault:8080` |
| `v2rayn` | internal + egress | 提供 `socks5://v2rayn:10808` 与 `http://v2rayn:5080`，两端口均不在宿主发布 |

三个服务都使用 `keep-id:uid=10001,gid=10001`、`cap_drop: ALL` 和 `no-new-privileges`，并清空宿主代理变量。只有 internal 配置了 `internal: true`。WebUI 默认绑定 `0.0.0.0:8090`，按实际访问范围调整 `TELEVAULT_BIND` 和防火墙。

## 准备部署

1. 将模板放在本机部署目录。首次部署时把 `.env.example` 复制成权限 0600 的 `.env`，将 `nasuser` 换成本机账户，检查数据、暂存、归档父目录。已有部署保留原有 `.env` 和密钥。
2. 创建仅部署用户可访问的 `data/`、`secrets/` 和暂存目录。新部署可在工作目录用下列命令创建独立的管理密钥。已存在时不会覆盖。

   ```bash
   install -d -m 700 data secrets
   (umask 077 && set -C && openssl rand -hex 32 > secrets/v2rayn_web_api_key && chmod 0400 secrets/v2rayn_web_api_key)
   ```

3. 核对挂载后运行 `podman-compose --env-file .env -f compose.yaml config`，确认无误再用 `podman-compose --env-file .env -f compose.yaml up -d`。配置输出和启动日志可能含私密信息，只在本地查看。
4. 新安装时从主应用的首次启动日志获取一次性初始化令牌，创建管理员，并在 WebUI 填入代理管理密钥。已有 `data/admin.json` 的部署不需要再次初始化。代理节点、登录态、Bot 凭据和归档目标由本机管理，不随此快照发布。

## 归档卷与 SELinux

`TELEVAULT_ARCHIVE_HOST` 指向归档卷的父目录。模板使用 `/mnt:/archive:rslave`，会把其他子挂载一并映射到应用，读写范围受权限和 SELinux 限制。**不要给这个父目录加 `:z` 或 `:Z`**，以免递归修改下属磁盘的标签。`/data:Z` 与 `/staging:z` 仅作用于各自专用目录。

在网页将 `mount_confirm` 目标设置为已挂载的子目录，例如 `/archive/Vault-2`。可用 `findmnt -M /mnt/Vault-2 -o TARGET,FSTYPE,MAJ:MIN` 核对本机挂载和设备号。设备号可能随解锁顺序或重启变化。目标卷未挂载或身份变化时应停止写入，重新核对并审批。不要回退到父目录。

## 更新与检查

```bash
podman-compose --env-file .env -f compose.yaml pull
podman-compose --env-file .env -f compose.yaml up -d --force-recreate televault ui-forward
podman inspect --format '{{.Name}} {{.Image}}' televault_televault_1 televault_ui-forward_1
```

以上步骤只重建应用和入站服务。代理数据保存在 `televault-v2rayn-data`，**禁止 `down -v`**。分别检查网页响应、存储探针、代理状态和 Bot 的 `bot_ready` 事件。登录、退出或停止后还需核对管理开关，取消登录不会自动恢复 Bot。
