# ssh-xfer 配置指南

> 当前工具已作为 skill 安装，CLI 不在 PATH。下文的 `ssh-xfer` 请换成 `scripts/ssh-xfer`（相对仓库或技能目录）；如果以后把它加入 PATH，命令才是 `ssh-xfer`。

`ssh-xfer` 只做一件事：用 `rsync` 通过 SSH 在**当前主机**和**对端主机**之间复制/同步文件。它不预设主机、目录、系统或网络环境，路径由调用者明确给出。

下文用变量表示示例值：

```bash
SSH_HOST=office-box                         # ~/.ssh/config 的 Host 别名
SSH_USER=alice                              # 对端登录用户
SSH_HOSTNAME=192.0.2.10                     # 对端地址
SSH_KEY=$HOME/.ssh/id_ed25519_office        # 当前主机的私钥
```

实际使用时替换成你自己的值。`SSH_HOST` 是别名，不是 IP；工具不会自动扫描或猜测。

## 1. 前置条件

| 侧 | 需要 |
|---|---|
| 当前主机 | `ssh`、`rsync`、`python3` |
| 对端主机 | `sshd`、`rsync`、有 `sh`（登录 shell 可以是 fish） |
| 网络 | 能访问 `SSH_HOST`；不要求 mDNS，也不要求特定路由方式 |

先确认当前主机：

```bash
ssh -V
rsync --version
python3 --version
```

对端主机：

```bash
ssh "$SSH_HOST" 'command -v rsync && rsync --version | head -1'
```

## 2. 配置 SSH Host 别名

在 `~/.ssh/config` 加一段。下面的大写名称是占位符，替换成上面的变量值：

```sshconfig
Host SSH_HOST
    HostName SSH_HOSTNAME
    User SSH_USER
    IdentityFile SSH_KEY
    IdentitiesOnly yes
    ConnectTimeout 5
    ServerAliveInterval 30
```

如果对端只监听 IPv4：

```sshconfig
    AddressFamily inet
```

验证：

```bash
ssh "$SSH_HOST" 'printf "ok\n"; printf "%s\n" "$HOME"'
```

## 3. 配置密钥登录

```bash
ssh-keygen -t ed25519 -f "$SSH_KEY" -C "$SSH_USER@$SSH_HOST"
ssh-copy-id -i "$SSH_KEY.pub" "$SSH_USER@$SSH_HOSTNAME"
ssh -o BatchMode=yes "$SSH_HOST" 'cat /etc/hostname'
```

当前主机权限：

```bash
chmod 700 ~/.ssh
chmod 600 "$SSH_KEY"
```

对端权限：

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

`ssh-xfer` 默认使用 `BatchMode=yes`，密钥不可用时快速失败，不会卡在密码提示。服务端是否禁用密码登录由你按自己的安全策略决定，工具不修改 sshd。

## 4. 准备对端的 rsync 与目录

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
ssh "$SSH_HOST" 'df -h "$HOME"; test -w "$HOME" && echo writable'
```

目标目录不需要预先创建，`rsync` 会创建最后一级；父目录必须存在。

## 5. 使用

`--host` 必填，也可以用环境变量。全局选项（`--host`、`--json`、`--dry-run`、`--quiet`、`--ssh-option`）放在子命令前后都可以：

```bash
export SSH_XFER_HOST="$SSH_HOST"
```

### HOST 从哪来

`SSH_HOST` 是 `~/.ssh/config` 里的 `Host` 别名，不是 IP。`ssh-xfer` 不会自动扫描或猜测：由调用者给出；agent 需要先问用户，或读取 `~/.ssh/config` 里的 `Host` 列表确认。`ssh-xfer --host "$SSH_HOST" doctor` 会用 `ssh -G` 显示实际解析的 user/hostname/port。

### 检查通道

```bash
scripts/ssh-xfer --host "$SSH_HOST" doctor
scripts/ssh-xfer --host "$SSH_HOST" doctor --path /srv/data
# --path 检查对端路径存在且可写
```

### 对端列目录

```bash
scripts/ssh-xfer --host "$SSH_HOST" ls /srv/data
scripts/ssh-xfer --host "$SSH_HOST" ls projects/2026
```

### 推送 / 拉取

```bash
# 当前主机 → 对端
scripts/ssh-xfer --host "$SSH_HOST" push ./report.pdf /srv/data/report.pdf
scripts/ssh-xfer --host "$SSH_HOST" push ~/Pictures/2026-12/ /srv/photos/2026-12/

# 对端 → 当前主机
scripts/ssh-xfer --host "$SSH_HOST" pull /srv/data/report.pdf ./downloads/
scripts/ssh-xfer --host "$SSH_HOST" pull /var/log/app/ ./logs/app/
```

路径就是 rsync 的语义：

- 当前主机路径：相对当前目录，或绝对路径；
- 对端路径：相对对端 `$HOME`，或以 `/` 开头的绝对路径；
- 目录带尾斜杠 = 同步内容，不带 = 把目录本身放进去。

### 镜像同步（会删除目标端多余文件）

```bash
# 先 dry-run
scripts/ssh-xfer --host "$SSH_HOST" sync ~/docs/ /srv/backup/docs/ --delete

# 确认后执行
scripts/ssh-xfer --host "$SSH_HOST" sync ~/docs/ /srv/backup/docs/ --delete --yes

# 反向：对端 → 当前主机
scripts/ssh-xfer --host "$SSH_HOST" sync /srv/backup/docs/ ~/docs/ --pull --delete --yes
```

不加 `--yes` 时，`--delete` 只会 dry-run，不会删除。

### 机器可读输出与日志

```bash
scripts/ssh-xfer --host "$SSH_HOST" --json doctor
scripts/ssh-xfer --host "$SSH_HOST" --json push ./a.bin /data/a.bin
scripts/ssh-xfer --host "$SSH_HOST" status
```

日志在 `~/.local/state/ssh-xfer/last.log`。

## 6. 最小验证

```bash
scripts/ssh-xfer --host "$SSH_HOST" doctor
printf 'hello\n' > /tmp/ssh-xfer-check.txt
scripts/ssh-xfer --host "$SSH_HOST" push /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.txt
scripts/ssh-xfer --host "$SSH_HOST" pull /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.back
cmp /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.back && echo ok
```

## 7. 排障

| 现象 | 检查 |
|---|---|
| `Could not resolve hostname` | `~/.ssh/config` 的 `HostName`；DNS 或 mDNS 是否可用 |
| `Connection timed out` | 22 是否可达；对端防火墙/安全组是否放行你的来源 |
| `Connection refused` | 对端 sshd 是否运行 |
| `Permission denied (publickey)` | `IdentityFile`、`IdentitiesOnly`、对端 `authorized_keys` 权限 |
| `rsync: command not found` | 对端没装 rsync，或在非登录 shell 的 PATH 外 |
| `No space left on device` | 对端 `df -h` |
| `Permission denied` 写对端 | 目标目录属主/权限；不要默认用 `sudo` |
| 传输中断 | 工具默认 `--partial`，重跑即可续传；大文件看 `status` |

工具不调用 `sudo`，也不自动改对端配置。
