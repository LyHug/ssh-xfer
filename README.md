# ssh-xfer

通用 SSH/rsync 文件传输工具。只做“SSH 已配好后，把指定路径的文件复制/同步到另一台主机”，不预设主机、交换区、系统或网络环境。

| 文件 | 说明 |
|---|---|
| [`scripts/ssh-xfer`](scripts/ssh-xfer) | CLI（Python 3） |
| [`SETUP.md`](SETUP.md) | 用户配置指南：SSH Host、密钥、远端 rsync、验证、排障 |
| [`SKILL.md`](SKILL.md) | agent 使用规则与命令选择 |
| [`NOTES.md`](NOTES.md) | 设计、接口、测试、当前状态 |

## 快速用法

```bash
./scripts/ssh-xfer --host HOST doctor
./scripts/ssh-xfer --host HOST push ~/a.bin /data/a.bin
./scripts/ssh-xfer --host HOST pull /data/a.bin ./a.bin
./scripts/ssh-xfer --host HOST sync ~/docs/ /data/docs/ --delete --yes
```

`--host` 是 `~/.ssh/config` 里的 Host 别名；路径完全由调用者给出。

## 状态

已作为 pi skill 安装到 `~/.pi/agent/skills/ssh-xfer`（magpie library 软链）；CLI 不在 PATH，使用随附的 `scripts/ssh-xfer`。未注册 MCP。现有 `*-sync` 脚本保留，迁移待批准。
