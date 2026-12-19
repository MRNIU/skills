# MRNIU Skills

个人维护的全局指令和 Agent Skills。两者可以分开安装，各 Skill 可按需链接到不同客户端。

| Skill | 用途 |
| --- | --- |
| [multi-review](multi-review/SKILL.md) | 由当前会话模型主持，按需邀请其他模型独立审查代码、设计、简化方案和历史结论。 |
| [smart-commit](smart-commit/SKILL.md) | 根据实际修改选择暂存范围，编写提交信息，按授权执行提交、推送或分支清理。 |
| [upstream-pr-driver](upstream-pr-driver/SKILL.md) | 核实 PR 边界和依赖，起草、审查或发布 PR。涉及提交时配合 `smart-commit`。 |

## 共享全局指令

只维护 [global/AGENTS.md](global/AGENTS.md) 这一份源文件。放在子目录可避免仓库根目录把个人偏好当成项目规则。文件包含本机的 `devbox` 约定，使用前按环境调整。

`~/.agents/AGENTS.md` 是共享入口。各客户端按自己的约定查找全局指令，以下为默认路径。

| 客户端 | 全局入口 |
| --- | --- |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/context/agent-instructions/README.md) | 启用 `agent-instructions` 时可直接读取 `~/.agents/AGENTS.md` |
| [Codex](https://developers.openai.com/codex/guides/agents-md/) | `~/.codex/AGENTS.md`，非空的 `AGENTS.override.md` 优先 |
| [Claude Code](https://code.claude.com/docs/en/memory) | `~/.claude/CLAUDE.md` |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions) | `~/.copilot/copilot-instructions.md` |

在仓库根目录运行。先建立共享入口，再为已安装的客户端添加链接。已有文件或链接会保留，内容不同的先手动合并。自定义了客户端配置目录时，按实际路径调整。

```sh
shared="$HOME/.agents/AGENTS.md"
mkdir -p "$HOME/.agents"
if [ ! -e "$shared" ] && [ ! -L "$shared" ]; then
  ln -s "$PWD/global/AGENTS.md" "$shared"
fi
if [ "$shared" -ef "$PWD/global/AGENTS.md" ]; then
  for entry in .codex/AGENTS.md .claude/CLAUDE.md .copilot/copilot-instructions.md; do
    path="$HOME/$entry"
    if [ -d "${path%/*}" ] && [ ! -e "$path" ] && [ ! -L "$path" ]; then
      ln -s "$shared" "$path"
    fi
  done
else
  printf '共享入口未指向本仓库，跳过客户端配置 %s\n' "$shared"
fi
```

仓库移动后更新共享入口即可。切换到缺少源文件的分支会使链接失效。

## 通过软链接安装 Skill

在仓库根目录执行以下命令。把 `target` 改为客户端读取 Skill 的目录，按需保留要安装的名称。示例跳过已存在的文件、目录和链接。

```sh
target="$HOME/.claude/skills"
mkdir -p "$target"
for name in multi-review smart-commit upstream-pr-driver; do
  if [ -e "$target/$name" ] || [ -L "$target/$name" ]; then
    printf '跳过已有路径 %s\n' "$target/$name"
    continue
  fi
  ln -s "$PWD/$name" "$target/$name"
done
```

只链接 Skill 目录，保留各客户端已有的其他内容。若客户端同时扫描多个目录，同名 Skill 只需链接一次。更新仓库后，软链接会指向同一份内容。移动仓库后需要更新链接。

## 多模型审查

明确调用 `$multi-review` 或要求跨模型审查时才向获准的外部模型发送材料。普通审查、本地独立子代理和仅要求对抗审查的任务留在本地。

| 调用示例 | 执行深度 |
| --- | --- |
| `$multi-review quick 检查这个提交` | 主持者与一名外部模型独立审查。发现严重风险时说明阻塞项和升级理由。 |
| `$multi-review 评估重构方案` | 默认 Standard。多模型并行审查，主持者合并补证后，仅对影响决策的分歧、严重风险或仍可检验的关键疑点发起反驳。 |
| `$multi-review deep 复核架构决策` | Deep 始终独立挑战最终建议和关键前提，即使首轮意见一致。 |

明确指定的深度优先。联合审查未指定深度时，明确要求对抗审查或涉及固件安全、控制权、失效保护等高风险决策会直接选择 Deep。反驳轮只发送待检验命题和必要证据。

`multi-review` 需要 Python 3 和运行中的本机 magpie 网关。脚本直接请求网关的 `/v1/chat/completions`，不经过 DSH 等 agent CLI。网关地址取 `MAGPIE_ADDR`，未设置时读 `~/.config/magpie/gateway.json`，默认 `127.0.0.1:3425`。按 [review.py](multi-review/scripts/review.py) 中 `REVIEWERS` 的模型 id 在 magpie 中暴露模型；凭据和路由由 magpie 管理。审查会把选定的材料发给相应供应商，使用前确认允许外发的范围。
