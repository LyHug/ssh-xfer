# ssh-xfer 配置指南

> 当前工具已作为 skill 安装，CLI 不在 PATH。下文的 `ssh-xfer` 请换成 `scripts/ssh-xfer`（相对仓库或技能目录）；如果以后把它加入 PATH，命令才是 `ssh-xfer`。

`ssh-xfer` 只做一件事：用 `rsync` 通过 SSH 在**当前主机**和**对端主机**之间复制/同步文件。它不预设主机、目录、系统或网络环境，路径由调用者明确给出。

下文用变量表示示例值：

```bash
SSH_HOST=peer                               # ~/.ssh/config 的 Host 别名
SSH_USER=alice                              # 对端登录用户
SSH_HOSTNAME=peer.example.lan               # 对端地址：DNS、mDNS 或 IP 均可
SSH_PORT=22                                 # SSH 端口
SSH_KEY=$HOME/.ssh/id_ed25519_peer          # 当前主机的私钥
SSH_ALLOW_CIDR=192.0.2.0/24                 # 允许连 22 的来源网段
```

实际使用时替换成你自己的值。`SSH_HOST` 是别名，不是 IP；工具不会自动扫描或猜测。

## 1. 前置条件

| 侧 | 需要 |
|---|---|
| 当前主机 | `ssh`、`rsync`、`python3` |
| 对端主机 | `sshd`、`rsync`、有 `sh`（登录 shell 可以是 bash、fish 等） |
| 网络 | 能访问 `SSH_HOST`；不要求 mDNS，也不要求特定路由方式 |

当前主机：

```bash
ssh -V
rsync --version
python3 --version
```

对端主机：

```bash
ssh "$SSH_HOST" 'command -v rsync && rsync --version | head -1'
```

## 2. SSH 两侧配置

SSH 通道不是只配一端：

- 当前主机需要指向对端的 `~/.ssh/config` 别名；
- 对端需要运行 sshd、准备 `authorized_keys`，并放行 22；
- 如果还要从对端发起，把两侧角色对调，重复本节。

### 2.1 当前主机：SSH 客户端别名

在 `~/.ssh/config` 加一段。下面的大写名称是占位符，替换成上面的变量值：

```sshconfig
Host SSH_HOST
    HostName SSH_HOSTNAME
    User SSH_USER
    Port SSH_PORT
    IdentityFile SSH_KEY
    IdentitiesOnly yes
    ConnectTimeout 5
    ConnectionAttempts 1
    ServerAliveInterval 30
```

如果对端 sshd 只监听 IPv4，建议加：

```sshconfig
    AddressFamily inet
```

这也能避免 `.local` 同时返回 IPv6 或容器网桥地址时连错。

验证：

```bash
ssh "$SSH_HOST" 'printf "ok\n"; printf "%s\n" "$HOME"'
```

### 2.2 对端主机：sshd

先确认密钥登录可用，再考虑禁用密码；保留一个已登录会话，避免锁死。

对端的 `sshd_config`（或 drop-in）常用组合：

```sshconfig
AddressFamily inet          # 可选：只接受 IPv4
PasswordAuthentication no
PermitRootLogin no
AllowUsers SSH_USER
```

- `AddressFamily inet` 只在对端没有 IPv6 或不想暴露 IPv6 时使用；
- `AllowUsers` 里的 `SSH_USER` 换成实际登录用户；
- 修改后先 `sshd -t`，再 reload；
- 不同发行版的服务名可能是 `sshd` 或 `ssh`。

```bash
sudo sshd -t && sudo systemctl reload sshd
ss -tln | grep ':22'
```

预期只看到实际使用的地址族；例如启用 `AddressFamily inet` 后只剩 `0.0.0.0:22`。

### 2.3 对端主机：防火墙

只对可信来源放行 TCP 22。不要为了测试长期开放 iperf3 端口或其他临时端口。

`ufw` 示例：

```bash
sudo ufw allow from "$SSH_ALLOW_CIDR" to any port 22 proto tcp
sudo ufw status
```

`nftables` 示例（放进自己的 input 表；不要 `flush ruleset`）：

```nft
iifname "<LAN_IF>" ip saddr <SSH_ALLOW_CIDR> tcp dport 22 accept
```

如果没有防火墙，至少确认 22 只对需要的主机/网段可达。

### 2.4 名字解析：DNS / mDNS / IP

`HostName` 可以是：

- DNS 名；
- mDNS 名（如 `peer.local`）；
- 静态 IP。

用 mDNS 时，两侧需要能互相解析；systemd-resolved 或 avahi 均可，但不要同时争用 5353。常见注意点：

- `.local` 可能同时返回 IPv6、Docker 网桥等多个地址，客户端加 `AddressFamily inet` 可只走 IPv4；
- 某些 AP 或 VLAN 会阻断组播，mDNS 会失效；此时用 DNS 或 IP；
- 用 mDNS 时建议 `ConnectTimeout 3`、`ConnectionAttempts 1`，快速失败而不是长时间等待。

mDNS 不是必需的。SSH 别名只要求 `HostName` 能解析；网络变化后改 `~/.ssh/config` 一处即可。

### 2.5 密钥

```bash
ssh-keygen -t ed25519 -f "$SSH_KEY" -C "$SSH_USER@$SSH_HOST"
ssh-copy-id -i "$SSH_KEY.pub" -p "$SSH_PORT" "$SSH_USER@$SSH_HOSTNAME"
ssh -o BatchMode=yes "$SSH_HOST" 'cat /etc/hostname'
```

权限：

```bash
chmod 700 ~/.ssh
chmod 600 "$SSH_KEY"
chmod 600 ~/.ssh/authorized_keys
```

`ssh-xfer` 默认使用 `BatchMode=yes`。如果私钥有 passphrase，需要提前用 `ssh-agent` 或 `AddKeysToAgent` 解锁；否则工具会快速失败而不是提示密码。

### 2.6 双向使用

`ssh-xfer` 可以在任意一端运行：

- 在 A 上运行，`--host` 指向 B；
- 在 B 上运行，`--host` 指向 A。

两侧各自维护自己的 `~/.ssh/config`、密钥和 sshd/防火墙；工具不假设哪一端是“客户端”或“服务端”。

## 3. 对端的 rsync 与目录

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

## 4. 使用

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

## 5. 最小验证

```bash
scripts/ssh-xfer --host "$SSH_HOST" doctor
printf 'hello\n' > /tmp/ssh-xfer-check.txt
scripts/ssh-xfer --host "$SSH_HOST" push /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.txt
scripts/ssh-xfer --host "$SSH_HOST" pull /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.back
cmp /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.back && echo ok
```

## 6. 排障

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
