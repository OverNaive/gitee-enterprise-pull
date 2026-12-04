# gitee-enterprise-pull

一个用于 **DeepSeek Harness（DSH）** 的 skill：批量列出并拉取 Gitee 企业（enterprise）下的全部或部分仓库。

不依赖专用脚本，所有步骤都是可复制的 shell 命令，跟着对话走即可：

1. 询问企业名与访问令牌
2. 调用 Gitee OpenAPI v5 分页列出企业下所有仓库（含私有）
3. 让你确认拉取范围与目标目录
4. 克隆到目标位置，已存在的仓库执行 `fetch --prune` + `pull --ff-only` 增量更新

## 安装

DSH 会扫描 `~/.dsh/skills`，把本仓库放到那里即可：

```bash
mkdir -p ~/.dsh/skills
git clone https://github.com/OverNaive/gitee-enterprise-pull.git \
  ~/.dsh/skills/gitee-enterprise-pull
```

目录结构必须是 `<name>/SKILL.md`，且 `name` 与目录名一致（kebab-case）。

## 使用

安装后有两种触发方式：

- 在输入框敲 `/`，从 **Skills** 分组里选择 `gitee-enterprise-pull`；或直接输入 `/gitee-enterprise-pull`
- 直接用自然语言描述需求，例如：

  > 帮我拉取 Gitee 企业 `your-enterprise` 下的所有仓库

随后按提示提供企业名和目标目录即可。

## 前置条件

| 依赖 | 说明 |
|---|---|
| Gitee 访问令牌 | 需要能访问该企业的仓库列表；无企业权限时接口返回 401 |
| SSH 公钥 | 传输走 `git@gitee.com:...`，需把公钥添加到 Gitee 账号 |
| `curl` / `jq` / `git` | 系统自带即可；bash 3.2+（macOS 自带版本可用） |

先用 `ssh -T git@gitee.com` 确认密钥可用，它应返回 `Hi <username>! You've successfully authenticated`。

## 行为说明

- **幂等**：重复执行只做增量同步，不会重建仓库；目标目录不是 git 仓库时跳过并报告，不会删除任何东西
- **只快进**：更新使用 `pull --ff-only`，宁可报"无法快进"也不产生 merge commit
- **分页完整**：`per_page=100` 循环取完，`type=all` 确保私有仓库不被漏掉
- **大仓库容错**：传输中断时可加 SSH 保活后单独重试，命令写在 skill 的失败处理表里
- **空仓库如实标注**：clone 成功但没有提交的仓库属于正常情况，不误报为失败

## 安全提醒

- 令牌只应放在环境变量或临时变量中，不要提交、不要写进 git remote
- 令牌会出现在对话内容里（若由用户直接粘贴），任务结束后建议轮换
- 批量克隆前确认磁盘余量，几十个仓库通常为 GB 级

## 兼容性

`SKILL.md` 使用 YAML frontmatter（`name` + `description`），DSH 通过该描述做模型侧匹配。其他读取 `SKILL.md` 的 agent harness 也可以直接使用，但 `/` 菜单等交互入口由各自的宿主实现。

## License

[MIT](LICENSE)
