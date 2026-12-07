# ssh-xfer

通用 SSH/rsync 文件传输工具。只做“SSH 已配好后，把指定路径的文件复制/同步到另一台主机”，不预设主机、交换区、系统或网络环境。

> `xfer` 是 transfer 的缩写；`ssh-xfer` 即“SSH 文件传输”。

## 目录

| 文档 | 内容 |
|---|---|
| [`docs/SETUP.md`](docs/SETUP.md) | 配置：两侧 SSH（客户端/sshd/防火墙/名字解析）、密钥、rsync、排障 |
| [`docs/USAGE.md`](docs/USAGE.md) | 使用与验证：HOST、doctor、ls、push/pull/sync、日志、最小验证 |
| [`SKILL.md`](SKILL.md) | agent 调用规则；配置与验证分别用 SETUP / USAGE |
| [`docs/NOTES.md`](docs/NOTES.md) | 设计、接口、测试、状态 |

> 让 agent 协助配置与验证：新主机从 [`docs/SETUP.md`](docs/SETUP.md) 开始，连接检查和最小传输验证按 [`docs/USAGE.md`](docs/USAGE.md)。

> skill 安装推荐使用 [magpie](https://github.com/yetone/magpie) 的 Library（资源库，集中管理 skills、MCP、instructions 等）。

## 快速用法

```bash
SSH_HOST=office-box
./scripts/ssh-xfer --host "$SSH_HOST" doctor
./scripts/ssh-xfer --host "$SSH_HOST" push ~/a.bin /data/a.bin
./scripts/ssh-xfer --host "$SSH_HOST" pull /data/a.bin ./a.bin
./scripts/ssh-xfer --host "$SSH_HOST" sync ~/docs/ /data/docs/ --delete --yes
```

`--host` 是 `~/.ssh/config` 里的 `Host` 别名；工具不扫描或猜测主机。

## 手动快捷方式

两侧安装同一份 `scripts/xfer-shortcut`，命令名相同；对端从 `~/.config/ssh-xfer/host` 读取：

```bash
xfer-push SRC DST
xfer-pull SRC DST
xfer-sync SRC DST [--pull] [--delete --yes]
```

`DST` 必须显式给出；`SSH_XFER_HOST` 可覆盖 host 配置。
