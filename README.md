# ssh-xfer

通用 SSH/rsync 文件传输工具。只做“SSH 已配好后，把指定路径的文件复制/同步到另一台主机”，不预设主机、交换区、系统或网络环境。

| 文件 | 说明 |
|---|---|
| [`scripts/ssh-xfer`](scripts/ssh-xfer) | CLI（Python 3） |
| [`SETUP.md`](SETUP.md) | 用户配置指南：两侧 SSH（客户端/sshd/防火墙/名字解析）、密钥、rsync、验证、排障 |
| [`SKILL.md`](SKILL.md) | agent 使用规则与命令选择 |
| [`NOTES.md`](NOTES.md) | 设计、接口、测试、当前状态 |

## 快速用法

```bash
SSH_HOST=office-box
./scripts/ssh-xfer --host "$SSH_HOST" doctor
./scripts/ssh-xfer --host "$SSH_HOST" push ~/a.bin /data/a.bin
./scripts/ssh-xfer --host "$SSH_HOST" pull /data/a.bin ./a.bin
./scripts/ssh-xfer --host "$SSH_HOST" sync ~/docs/ /data/docs/ --delete --yes
```

`--host` 是 `~/.ssh/config` 里的 `Host` 别名；工具不扫描或猜测主机。
