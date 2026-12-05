# ssh-xfer-记录

> 记录时间：2026-12-04 ｜ 用途：通用 SSH/rsync 文件传输工具 ｜ 归档：`~/OpenSourceProject/ssh-xfer/`
> 相关：独立仓库；原通道记录在 infra 仓库 `remote/arch2514-cachyos2514/`（本地）

## 结论

- **选 Skill + CLI，不做 MCP**：通道本质是 `ssh`/`rsync`，CLI 足够；MCP 会多一层常驻服务。
- **一份脚本两侧共用**：主机由 `--host` 指定，方向由 `push`/`pull` 指定；不再按主机名生成两份定制脚本。
- **路径由调用者指定**：没有默认传输根、没有交换区、没有 `init`。
- **暂不安装**：只放在本目录开发和测试，不写 `~/.pi/agent/skills/`，不注册 MCP。
- 现有 `arch2514-sync` / `cachyos2514-sync` 保留；工具稳定后再迁移成 wrapper 或删除。

## 接口

```bash
ssh-xfer --host HOST doctor [--path REMOTE_PATH]
ssh-xfer --host HOST ls REMOTE_PATH
ssh-xfer --host HOST push LOCAL REMOTE
ssh-xfer --host HOST pull REMOTE LOCAL
ssh-xfer --host HOST sync SRC DST [--pull] [--delete --yes]
ssh-xfer --host HOST status
```

- `--host` 必填，或 `SSH_XFER_HOST`；不内置默认主机。
- 本地路径：相对当前目录或绝对；远端路径：相对远端 `$HOME` 或绝对。
- 默认 rsync 参数：`-a --partial --human-readable --protect-args`，加 `--info=progress2`。
- `--json` 输出结构化结果；`--dry-run` 透传 `-n`。
- `--delete` 只用于 `sync`，必须同时 `--yes`，否则自动 dry-run 并退出 2。
- 日志：`~/.local/state/ssh-xfer/last.log`。

## 安全边界

- 工具不做路径沙箱：路径按调用者给的执行，和 rsync 一致。
- `--delete` 需要显式 `--yes`；未确认只 dry-run。
- 不调用 `sudo`，不打印密钥。
- SKILL.md 要求 agent 不主动传 `.ssh`、私钥、`.env` 等；用户明确要求时才传。

## 测试

| 项 | 结果 |
|---|---|
| `python3 -m py_compile` | 通过 |
| `doctor --host arch2514` | 通过（ssh、远端 rsync、磁盘） |
| `push` 小文件 + `pull` 回读 | 通过（15B，`cmp` 一致） |
| `sync --delete` 无 `--yes` | 通过：dry-run，退出 2，目标多余文件未删 |
| `sync --delete --yes` | 通过：目标多余文件被删 |
| `sync --pull` | 通过 |
| 缺少 `--host` | 通过：退出 2，提示 `--host` |
| `--json doctor` | 通过 |

## 后续

- [ ] 安装到 `~/.pi/agent/skills/ssh-xfer/`
- [ ] 把现有 `*-sync` 迁移为 `ssh-xfer --host ...` wrapper，或删除
- [ ] 清理 `remote/.../artifacts/*-sync` 副本
- [ ] 评估 MCP（暂不做）
