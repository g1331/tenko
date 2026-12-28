# 部署指南

本文面向第一次部署 Tenko 的使用者，覆盖从空白机器安装、配置、对接 NapCat、开启
WebUI、配置 `systemd` 后台常驻，到数据备份与常见问题排查的完整流程。

后续的版本更新、回滚与升级器原理见 [升级与回滚](upgrade.md)；全部配置项说明见
[配置参考](configuration.md)。

## 1. 环境准备

- **操作系统**：推荐 Linux（Ubuntu / Debian 等）；也可在 macOS 或 Windows 运行。
  如需用 `systemd` 托管并支持自动升级重启，要求 `systemd >= 248`（可通过
  `systemctl --version` 查看）。
- **Python 与依赖工具**：需要 Python `3.11`–`3.13` 和 [uv](https://docs.astral.sh/uv/)。
  **只需安装 `uv`**——系统里没有合适版本的 Python 时，`uv sync` 会自动下载。
- **协议端**：任一支持 OneBot 11 反向 WebSocket 的协议端，推荐
  [NapCat](https://github.com/NapNeko/NapCatQQ)。

在 Linux / macOS 安装 `uv`：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

安装后重新打开终端（或执行 `source ~/.local/bin/env`），确认可用：

```bash
uv --version
```

> 如果目标机器的默认 Python 版本低于 3.11 或高于 3.13，可提前运行
> `uv python install 3.12`；后续执行 `uv sync` 时也会自动选择兼容版本。

## 2. 获取 Tenko 并安装依赖

选择一个**固定目录**作为部署根目录（下文以 `/srv/tenko` 为例，也可用 `~/tenko`）。
以后使用 `/升级` 或 WebUI 升级时，配置、数据库和虚拟环境都会留在部署根目录中，
不需要再移动目录。

### 方式 A：下载发布压缩包（推荐，无需 Git）

到 [Releases](https://github.com/g1331/tenko/releases/latest) 查看最新正式版本号
（例如 `v4.0.0`），下载对应的 `tenko-<版本>.tar.gz` 并直接解压到部署目录：

```bash
mkdir -p /srv/tenko
curl -fL "https://github.com/g1331/tenko/releases/download/v4.0.0/tenko-v4.0.0.tar.gz" -o /tmp/tenko.tar.gz
tar -xzf /tmp/tenko.tar.gz --strip-components=1 -C /srv/tenko
rm -f /tmp/tenko.tar.gz
cd /srv/tenko
```

> `--strip-components=1` 会去掉压缩包顶层的 `tenko-v4.0.0/` 目录，让文件直接落在
> `/srv/tenko` 下，方便后续原地升级。

### 方式 B：通过 Git 克隆

```bash
git clone https://github.com/g1331/tenko.git /srv/tenko
cd /srv/tenko
git checkout v4.0.0   # 切换到最新正式版标签，避免直接跟踪未冻结的 main
```

### 安装依赖

在部署根目录执行：

```bash
uv sync
```

### 可选：安装图片渲染浏览器

`/状态`、`/统计`、异常报告等输出支持离线渲染为图片；不安装浏览器时会自动回退为
纯文本，不影响其他功能。模板已内置中文字体，不需要额外安装字体包。

在 Linux 服务器上安装 Chromium 及其所需的系统动态库：

```bash
uv run python -m playwright install --with-deps chromium
```

如果当前用户没有 `sudo` 权限，先去掉 `--with-deps` 运行 `install chromium`，再请管理员
执行 `uv run python -m playwright install-deps chromium`。

## 3. 编写最小配置并预检

从示例模板复制配置文件：

```bash
cp config/tenko.toml.example config/tenko.toml
```

编辑 `config/tenko.toml`，首次运行重点检查以下 4 项：

1. **填写 Master 的 QQ 号（必填）**：在 `[basic]` 中把 `YOUR_QQ_ID` 改为你自己的 QQ 号
   （可填多个）：

   ```toml
   [basic]
   superusers = { qq-client = ["123456789"] }
   ```

2. **设置 OneBot 鉴权令牌（强烈建议）**：生成一段随机字符串填入 `[onebot].access_token`
   （可通过 `openssl rand -hex 24` 生成）：

   ```toml
   [onebot]
   listen_host = "127.0.0.1"
   listen_port = 8080
   access_token = "这里填随机生成的密钥"
   ```

   > 若 `listen_host` 不是本机回环地址（例如改成 `0.0.0.0`），Tenko 强制要求设置
   > 非空的 `access_token`，否则启动时直接报错。

3. **确认升级源（默认无需修改）**：模板已默认配置 `source = "github_release"`、
   `channel = "stable"`，无论压缩包还是 Git 部署都可以直接通过 `/检查更新`、`/升级` 更新。
4. **按需开启 WebUI**：需要浏览器管理面板时，把 `[webui].enabled` 改为 `true`（详见第 5 节）。

改完后先运行 `--dry-run` 校验配置（不会打开端口或建立连接）：

```bash
uv run python -m tenko --dry-run
```

看到类似以下输出即说明配置合法：

```text
Tenko dry-run: configuration loaded; no network connection opened
OneBot 11 reverse WebSocket endpoint: ws://127.0.0.1:8080/onebot/v11/ws
```

## 4. 接入协议端（以 NapCat 为例）与首次启动

Tenko 作为**反向 WebSocket 服务端**监听端口，等待 NapCat 主动连过来。

在 NapCat 的网络配置中，新建一条 **OneBot 11 WebSocket 客户端**（注意不是“WebSocket 服务端”）：

| NapCat 配置项 | 填写内容 |
| --- | --- |
| 类型 | WebSocket 客户端（反向 WS） |
| URL（同机部署） | `ws://127.0.0.1:8080/onebot/v11/ws` |
| Token | 与 `config/tenko.toml` 的 `[onebot].access_token` 完全一致 |
| 消息格式 | Array（默认） |

### Docker 或跨机部署 NapCat

- **NapCat 与 Tenko 在同一台宿主机，但 NapCat 跑在 Docker 里**：
  - 最简单的方式是给 NapCat 容器使用 `network_mode: host`，URL 照旧填
    `ws://127.0.0.1:8080/onebot/v11/ws`；
  - 若使用桥接网络，需把 Tenko 的 `[onebot].listen_host` 改为宿主机网桥地址或 `0.0.0.0`
    （必须同时配置 `access_token`），并用防火墙拦截公网访问 `8080` 端口。
- **NapCat 与 Tenko 在不同机器**：同样把 Tenko 的 `listen_host` 设为内网地址或 `0.0.0.0`、
  配置强 `access_token`，仅对协议端 IP 放行 `8080` 端口（或通过内网隧道连接）。

### 首次前台启动与验证

在部署根目录执行标准启动器：

```bash
./scripts/launcher.sh
```

确认以下现象即部署跑通：

1. 终端日志显示数据库迁移完成、插件加载完成、监听在 `8080` 端口；
2. NapCat 连接成功后，日志打印 bot 账号上线，Master 收到启动通知；
3. 用 Master QQ 给 bot 发私聊或群消息 `/帮助`、`/状态`，收到正常回复。

验证无误后按 `Ctrl+C` 优雅退出，再按第 6 节配置后台常驻。

## 5. 启用 WebUI 管理面板（可选）

1. 编辑 `config/tenko.toml`，开启 `[webui]`：

   ```toml
   [webui]
   enabled = true
   allowed_ips = ["127.0.0.1"]
   ```

2. 获取默认账号 `master` 的登录密码（任选一种方式）：
   - **命令行（未连接 QQ 或首次部署推荐）**：在部署根目录执行
     ```bash
     uv run python -m tenko webui-passwd
     ```
     标准输出会打印 `username` 和 `password`，正在运行的 Tenko 会立即生效。
   - **QQ 私聊**：用 Master QQ 私聊 bot 发送 `/面板重置密码`。

3. 访问面板：
   - 本机浏览器直接打开 `http://127.0.0.1:8080/webui/`；
   - 面板在远程服务器、不想公网暴露时，推荐用 SSH 端口转发临时访问：
     ```bash
     ssh -L 8080:127.0.0.1:8080 user@你的服务器地址
     ```
     随后在本机打开 `http://127.0.0.1:8080/webui/`；
   - 需要通过 HTTPS 域名长期访问时，按 [WebUI 管理面板](webui.md#通过域名访问) 配置
     nginx 反向代理（注意只转发 `/webui`，不要把同端口的 OneBot 接口暴露出去）。

## 6. 后台常驻运行

生产环境推荐用 `systemd` 托管 `./scripts/launcher.sh`。启动器会固定部署根目录为工作目录，
并在 `/升级`、`/回滚` 时负责切换到目标版本代码。

先在服务器上确认 `uv` 的绝对路径（`systemd` 默认 `PATH` 不包含 `~/.local/bin`）：

```bash
which uv
# 常见输出：/home/<用户>/.local/bin/uv 或 /root/.local/bin/uv 或 /usr/local/bin/uv
```

### 方案 A：普通用户 `systemd` 服务（推荐）

适合使用普通非 `root` 用户登录和运行 Tenko 的 Linux 服务器。

创建 `~/.config/systemd/user/tenko.service`（路径按实际部署目录和 `which uv` 结果修改）：

```ini
[Unit]
Description=Tenko chat group bot
After=network-online.target
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
WorkingDirectory=/srv/tenko
Environment=UV=%h/.local/bin/uv
ExecStart=/srv/tenko/scripts/launcher.sh
KillSignal=SIGINT
TimeoutStopSec=90
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```

启用并启动服务：

```bash
systemctl --user daemon-reload
systemctl --user enable --now tenko
loginctl enable-linger "$USER"   # 退出 SSH 后仍保持运行、开机自启
```

日常查看状态和日志：

```bash
systemctl --user status tenko
journalctl --user -u tenko -f
systemctl --user restart tenko
```

### 方案 B：系统级 `systemd` 服务（`root` 服务器或专用账号）

如果服务器直接使用 `root` 操作（执行 `systemctl --user` 时常见
`Failed to connect to bus`），或者希望以独立系统账号运行，请使用系统级服务。

创建 `/etc/systemd/system/tenko.service`（建议把 `User` 设为非 `root` 专用用户并确保
`/srv/tenko` 归属该用户；如确实以 `root` 运行则 `User=root` 并把 `UV=` 指向 `which uv`
的结果）：

```ini
[Unit]
Description=Tenko chat group bot
After=network-online.target
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Type=simple
User=tenko
WorkingDirectory=/srv/tenko
Environment=UV=/home/tenko/.local/bin/uv
ExecStart=/srv/tenko/scripts/launcher.sh
KillSignal=SIGINT
TimeoutStopSec=90
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

启用并启动服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tenko
```

日常查看状态和日志：

```bash
sudo systemctl status tenko
sudo journalctl -u tenko -f
sudo systemctl restart tenko
```

### 服务文件里的关键配置说明

- **`ExecStart` 必须直接调用 `scripts/launcher.sh`**（或用 `exec` 转发到它）。Tenko 通过
  `systemd` 注入的 `SYSTEMD_EXEC_PID` 识别自己由 `systemd` 托管（需要 `systemd >= 248`）；
  识别成功后 `/升级`、`/回滚`、`/重启` 会让进程以退出码 `0` 优雅退出，交由 `systemd` 拉起，
  不会再额外派生 watcher 抢端口。
- **`Restart=always`**：不能写成 `on-failure`，否则正常退出码 `0` 的 `/重启` 和 `/升级`
  不会被重新拉起。
- **`KillSignal=SIGINT` 与 `TimeoutStopSec=90`**：走与 `Ctrl+C` 相同的优雅关闭路径，留足关闭
  Web 服务与多账号连接的时间。
- **`StartLimitBurst=5`**：升级到启动即崩溃的版本时，自动回滚流程在 `StartLimitIntervalSec`
  内最多需要连续拉起 3 次，上限不能低于 3。

更多自动回滚细节见 [升级与回滚](upgrade.md#systemd-托管下的启动失败回滚)。

### 不使用 `systemd` 的场景

在 `tmux` / `screen`、macOS 或 Windows 下，直接运行 `./scripts/launcher.sh`（Windows 可运行
`uv run python -m tenko`）。Tenko 识别到非 `systemd` 环境时，执行 `/升级`、`/回滚`、`/重启`
会自动派生独立的 detached watcher 等待旧进程退出并拉起新进程。

## 7. 数据目录、备份与迁移

部署根目录中只有以下 3 处需要备份；`.venv/` 和代码文件都可以随时重新安装：

| 路径 | 内容 | 重要性 |
| --- | --- | --- |
| `config/tenko.toml` | 全部配置（包含扩展插件的 `[plugin_config.*]`） | 必备份 |
| `.tenko/` | 主数据库 `tenko.db`、升级历史与版本目录、扩展插件锁/状态/独立数据、异常取证 | 必备份 |
| `.entari/` | Entari 数据目录（含数据库迁移状态 `migrations_lock.json` 和可选日志文件） | **必备份**（丢失会让迁移器误判为全新库） |

### 迁移到新服务器

1. 在旧服务器停止 Tenko（避免拷贝正在写入的 SQLite 数据库）；
2. 将 `config/tenko.toml`、`.tenko/`、`.entari/` 打包拷贝到新服务器的部署目录；
3. 在新服务器按第 2 节下载同版本（或最新兼容版本）Tenko 到同一目录并执行 `uv sync`；
4. 如果安装过扩展插件，同步恢复插件包：
   ```bash
   uv run python -m tenko plugins sync
   ```
5. 执行 `uv run python -m tenko --dry-run` 校验无误后启动服务。

> **注意**：部署环境里已装扩展插件时，之后如手工执行依赖同步，务必使用
> `uv sync --inexact`（默认的精确 `uv sync` 会把扩展插件卸载掉）。若不慎跑了默认
> `uv sync`，补跑一次 `uv run python -m tenko plugins sync` 即可按插件锁恢复。

## 8. 常见问题排查

- **启动报 `没有配置通知接收方`**
  `[basic].superusers` 和 `[notify].group` 至少要填一个，检查 `config/tenko.toml` 是否忘记去掉占位符或留空。
- **启动报 `onebot.listen_host 不是回环地址时，必须设置 access_token`**
  将 `listen_host` 改成 `0.0.0.0` 或局域网 IP 后，必须同时填写非空的 `[onebot].access_token`。
- **Tenko 已启动，但 NapCat 连不上**
  1. 确认 NapCat 建的是 **WebSocket 客户端（反向 WS）**，而非服务端；
  2. 确认 URL 完整路径为 `ws://<地址>:<端口>/onebot/v11/ws`（注意末尾 `/ws`）；
  3. 确认双方 `access_token` 完全一致（不含多余空格）；
  4. NapCat 在 Docker 桥接网络里时，`127.0.0.1` 指向容器自身而非宿主机，改用 `host` 网络或按第 4 节调整监听地址与防火墙。
- **`/状态` 输出的是纯文本而不是图片**
  Playwright Chromium 未安装或缺少 Linux 系统依赖，日志中会出现 `图片渲染不可用，将使用文本回退`。按第 2 节运行 `uv run python -m playwright install --with-deps chromium` 后重启即可。
- **打开 WebUI 返回 403**
  - 直接访问时：客户端 IP 不在 `[webui].allowed_ips` 白名单内；
  - 经 nginx 反代访问时：缺少 `proxy_set_header Host $host;` 或 `X-Forwarded-Proto $scheme;`，或代理不在本机时未设置 `FORWARDED_ALLOW_IPS` 环境变量，详见 [WebUI 管理面板](webui.md#通过域名访问)。
- **执行 `systemctl --user` 报 `Failed to connect to bus`**
  通常发生在直接使用 `root` SSH 登录的场景，改用第 6 节的**方案 B（系统级服务 `/etc/systemd/system/tenko.service`）**。
- **`systemd` 启动服务提示找不到 `uv`**
  检查 `which uv` 的输出，把服务文件中的 `Environment=UV=...` 改为实际绝对路径，再执行 `daemon-reload` 并重启。
