# ssh-xfer 使用与验证

> 先在 [SETUP.md](SETUP.md) 配好 SSH、密钥和对端 rsync；本文沿用其中的 `SSH_HOST` 等变量。
> CLI 在 `scripts/ssh-xfer`；未加入 PATH 时直接使用该路径。

## 1. 使用

`--host` 必填，也可以用环境变量。全局选项（`--host`、`--json`、`--dry-run`、`--quiet`、`--ssh-option`）放在子命令前后都可以：

```bash
export SSH_XFER_HOST="$SSH_HOST"
```

### 1.1 HOST 从哪来

`SSH_HOST` 是 `~/.ssh/config` 里的 `Host` 别名，不是 IP。`ssh-xfer` 不会自动扫描或猜测：由调用者给出；agent 需要先问用户，或读取 `~/.ssh/config` 里的 `Host` 列表确认。`ssh-xfer --host "$SSH_HOST" doctor` 会用 `ssh -G` 显示实际解析的 user/hostname/port。

### 1.2 检查通道

```bash
scripts/ssh-xfer --host "$SSH_HOST" doctor
scripts/ssh-xfer --host "$SSH_HOST" doctor --path /srv/data
# --path 只能跟在 doctor 后面，不是全局选项
# 检查对端路径存在且可写
```

### 1.3 对端列目录

```bash
scripts/ssh-xfer --host "$SSH_HOST" ls /srv/data
scripts/ssh-xfer --host "$SSH_HOST" ls projects/2026
```

### 1.4 推送 / 拉取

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

### 1.5 镜像同步（会删除目标端多余文件）

```bash
# 先 dry-run
scripts/ssh-xfer --host "$SSH_HOST" sync ~/docs/ /srv/backup/docs/ --delete

# 确认后执行
scripts/ssh-xfer --host "$SSH_HOST" sync ~/docs/ /srv/backup/docs/ --delete --yes

# 反向：对端 → 当前主机
scripts/ssh-xfer --host "$SSH_HOST" sync /srv/backup/docs/ ~/docs/ --pull --delete --yes
```

不加 `--yes` 时，`--delete` 只会 dry-run，不会删除。

### 1.6 机器可读输出与日志

```bash
scripts/ssh-xfer --host "$SSH_HOST" --json doctor
scripts/ssh-xfer --host "$SSH_HOST" --json push ./a.bin /data/a.bin
scripts/ssh-xfer --host "$SSH_HOST" status
```

日志在 `~/.local/state/ssh-xfer/last.log`。

### 1.7 手动快捷方式

两侧安装同一份 `xfer-shortcut`，命令相同；对端从 `~/.config/ssh-xfer/host` 读取：

```bash
xfer-push SRC DST
xfer-pull SRC DST
xfer-sync SRC DST [--pull] [--delete --yes]
```

`DST` 必须显式给出；`SSH_XFER_HOST` 可覆盖 host 配置。PATH 不含 `~/.local/bin` 时用 `~/.local/bin/xfer-push`。

## 2. 最小验证

```bash
scripts/ssh-xfer --host "$SSH_HOST" doctor
printf 'hello\n' > /tmp/ssh-xfer-check.txt
scripts/ssh-xfer --host "$SSH_HOST" push /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.txt
scripts/ssh-xfer --host "$SSH_HOST" pull /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.back
cmp /tmp/ssh-xfer-check.txt /tmp/ssh-xfer-check.back && echo ok
```

> 连接/权限/防火墙等问题见 [SETUP.md](SETUP.md#4-排障)。
