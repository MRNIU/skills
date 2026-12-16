# MRNIU Skills

个人维护的 Agent Skills。每个目录是一份独立的 Skill，可按需链接到不同客户端。

| Skill | 用途 |
| --- | --- |
| [multi-review](multi-review/SKILL.md) | 由 GPT 主持，使用 DSH 并行调用 Claude、DeepSeek 和 Gemini Carbon，复核代码、架构和历史结论。 |
| [smart-commit](smart-commit/SKILL.md) | 根据实际修改选择暂存范围，编写提交信息，按授权执行提交、推送或分支清理。 |
| [upstream-pr-driver](upstream-pr-driver/SKILL.md) | 核实 PR 边界和依赖，起草、审查或发布 PR。涉及提交时配合 `smart-commit`。 |

## 通过软链接安装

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

`multi-review` 需要 Python 3、可执行的 `dsh` 和已配置的模型。按 [reviewers.json](multi-review/scripts/reviewers.json) 中的名称配置 DSH，或将选择器改为自己的路由。网关地址和凭据由本机 DSH 管理。审查会把选定的材料发给相应供应商，使用前确认允许外发的范围。
