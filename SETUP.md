# ssh-xfer 配置指南

> 当前工具已作为 skill 安装，CLI 不在 PATH。下文的 `ssh-xfer` 请换成 `scripts/ssh-xfer`（相对仓库或技能目录）；如果以后把它加入 PATH，命令才是 `ssh-xfer`。

`ssh-xfer` 只做一件事：用 `rsync` 通过 SSH 在本地和远端之间复制/同步文件。它不预设主机、目录、系统或网络环境，路径由调用者明确给出。

## 1. 前置条件

| 侧 | 需要 |
|---|---|
| 本地 | `ssh`、`rsync`、`python3` |
| 远端 | `sshd`、`rsync`、有 `sh`（登录 shell 可以是 fish） |
| 网络 | 能访问 SSH Host；不要求 mDNS，也不要求特定路由方式 |

先确认本地：

```bash
ssh -V
rsync --version
python3 --version
```

远端：

```bash
ssh HOST 'command -v rsync && rsync --version | head -1'
```

## 2. 配置 SSH Host 别名

在 `~/.ssh/config` 加一段，后续都用别名 `HOST`：

```sshconfig
Host office-box
    HostName 192.0.2.10
    User alice
    IdentityFile ~/.ssh/id_ed25519_office
    IdentitiesOnly yes
    ConnectTimeout 5
    ServerAliveInterval 30
```

如果网络需要强制 IPv4（例如只监听 IPv4 的 sshd）：

```sshconfig
    AddressFamily inet
```

验证：

```bash
ssh HOST 'printf "ok\n"; printf "%s\n" "$HOME"'
```

## 3. 配置密钥登录

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_office -C 'office-box'
ssh-copy-id -i ~/.ssh/id_ed25519_office.pub alice@192.0.2.10
ssh -o BatchMode=yes HOST 'cat /etc/hostname'
```

远端权限：

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

`ssh-xfer` 默认使用 `BatchMode=yes`，密钥不可用时快速失败，不会卡在密码提示。服务端是否禁用密码登录由你按自己的安全策略决定，工具不修改 sshd。

## 4. 准备远端 rsync 与目录

按发行版安装：

```bash
# Arch
sudo pacman -S --needed rsync

# Debian / Ubuntu
sudo apt install rsync

# Fedora
sudo dnf install rsync
```

检查磁盘和写权限：

```bash
ssh HOST 'df -h "$HOME"; test -w "$HOME" && echo writable'
```

目标目录不需要预先创建，`rsync` 会创建最后一级；父目录必须存在。

## 5. 使用

`--host` 必填，也可以用 `SSH_XFER_HOST`。全局选项（`--host`、`--json`、`--dry-run`、`--quiet`、`--ssh-option`）放在子命令前后都可以：

```bash
export SSH_XFER_HOST=office-box
```

### 检查通道

```bash
ssh-xfer --host HOST doctor
ssh-xfer --host HOST doctor --path /srv/data
# --path 检查远端路径存在且可写
```

### 远程列目录

```bash
ssh-xfer --host HOST ls /srv/data
ssh-xfer --host HOST ls projects/2026
```

### 推送 / 拉取

```bash
# 本地 → 远端
ssh-xfer --host HOST push ./report.pdf /srv/data/report.pdf
ssh-xfer --host HOST push ~/Pictures/2026-12/ /srv/photos/2026-12/

# 远端 → 本地
ssh-xfer --host HOST pull /srv/data/report.pdf ./downloads/
ssh-xfer --host HOST pull /var/log/app/ ./logs/app/
```

路径就是 rsync 的语义：

- 本地：相对当前目录，或绝对路径；
- 远端：相对远端 `$HOME`，或以 `/` 开头的绝对路径；
- 目录带尾斜杠 = 同步内容，不带 = 把目录本身放进去。

### 镜像同步（会删除目标端多余文件）

```bash
# 先 dry-run
ssh-xfer --host HOST sync ~/docs/ /srv/backup/docs/ --delete

# 确认后执行
ssh-xfer --host HOST sync ~/docs/ /srv/backup/docs/ --delete --yes

# 反向：远端 → 本地
ssh-xfer --host HOST sync /srv/backup/docs/ ~/docs/ --pull --delete --yes
```

不加 `--yes` 时，`--delete` 只会 dry-run，不会删除。

### 机器可读输出与日志

```bash
ssh-xfer --host HOST --json doctor
ssh-xfer --host HOST --json push ./a.bin /data/a.bin
ssh-xfer --host HOST status
```

日志在 `~/.local/state/ssh-xfer/last.log`。

## 6. 最小验证

```bash
ssh-xfer --host HOST doctor
printf 'hello\n' > /tmp/ssh-xfer-check.txt
ssh-xfer --host HOST push /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.txt
ssh-xfer --host HOST pull /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.back
cmp /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.back && echo ok
```

## 7. 排障

| 现象 | 检查 |
|---|---|
| `Could not resolve hostname` | `~/.ssh/config` 的 `HostName`；DNS 或 mDNS 是否可用 |
| `Connection timed out` | 22 是否可达；远端防火墙/安全组是否放行你的来源 |
| `Connection refused` | 远端 sshd 是否运行 |
| `Permission denied (publickey)` | `IdentityFile`、`IdentitiesOnly`、远端 `authorized_keys` 权限 |
| `rsync: command not found` | 远端没装 rsync，或在非登录 shell 的 PATH 外 |
| `No space left on device` | 远端 `df -h` |
| `Permission denied` 写远端 | 目标目录属主/权限；不要默认用 `sudo` |
| 传输中断 | 工具默认 `--partial`，重跑即可续传；大文件看 `status` |

工具不调用 `sudo`，也不自动改远端配置。
