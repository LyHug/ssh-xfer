# ssh-xfer

通用 SSH/rsync 文件传输工具。只做“SSH 已配好后，把指定路径的文件复制/同步到另一台主机”，不预设主机、交换区、系统或网络环境。

## 目录

| 读者 | 文档 |
|---|---|
| 用户 · 配置 | [`docs/SETUP.md`](docs/SETUP.md)：两侧 SSH（客户端/sshd/防火墙/名字解析）、密钥、rsync、排障 |
| 用户 · 使用与验证 | [`docs/USAGE.md`](docs/USAGE.md)：HOST、doctor、ls、push/pull/sync、日志、最小验证 |
| agent | [`SKILL.md`](SKILL.md)：调用规则、路径与安全边界（保持在根目录，供技能发现） |
| 维护 | [`docs/NOTES.md`](docs/NOTES.md)：设计、接口、测试、状态 |

## 给 agent

- 配置新主机：按 [`docs/SETUP.md`](docs/SETUP.md)。
- 连接检查与最小传输验证：按 [`docs/USAGE.md`](docs/USAGE.md)。
- [`SKILL.md`](SKILL.md) 只规定调用规则与边界；不要凭它猜 SSH 配置。

## 快速用法

```bash
SSH_HOST=office-box
./scripts/ssh-xfer --host "$SSH_HOST" doctor
./scripts/ssh-xfer --host "$SSH_HOST" push ~/a.bin /data/a.bin
./scripts/ssh-xfer --host "$SSH_HOST" pull /data/a.bin ./a.bin
./scripts/ssh-xfer --host "$SSH_HOST" sync ~/docs/ /data/docs/ --delete --yes
```

`--host` 是 `~/.ssh/config` 里的 `Host` 别名；工具不扫描或猜测主机。
