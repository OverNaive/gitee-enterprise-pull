---
name: gitee-enterprise-pull
description: 当用户要批量拉取 Gitee 企业（enterprise）下的全部或部分仓库代码时使用，也适用于"把某个 Gitee 企业/组织整个镜像到本地"的请求；收集 GITEE_TOKEN 与企业名，调用 Gitee OpenAPI v5 列出仓库，确认目标目录后克隆或增量更新。
---

# Gitee 企业代码拉取

不依赖专用脚本，按下面的命令逐步执行即可。前置：`curl`、`jq`、`git`；传输走 SSH（`git@gitee.com:...`），要求本机公钥已添加到 Gitee 账号（先用 `ssh -T git@gitee.com` 确认）。

## 步骤 1 · 收集 token 与企业名

用一次 `ask_user_question` 同时问：**企业路径名**（企业页 URL 里 `/enterprises/<ent>` 的那一段）和 **访问令牌**。

- 先看会话环境里是否已有 `GITEE_TOKEN`；有就直接用，不要重复索取。
- 令牌**不回显**、不写进回复。若用户直接粘贴，就把它放进变量，后续命令只引用变量名：

```bash
TOK='<token>'          # 只在本次会话内使用
ENT='<企业名>'
```

- 更稳妥的做法：让用户自行 `export GITEE_TOKEN=...` 后重启终端，命令里只用 `$GITEE_TOKEN`，令牌不进命令文本。
- 收尾时提醒用户：令牌已出现在对话里，建议之后轮换。

## 步骤 2 · 拉取仓库清单

直接请求，不要先单独做一次"验证令牌"的调用；失败时把接口原话转述给用户。

```bash
body=$(curl -sS --max-time 30 --retry 3 \
  "https://gitee.com/api/v5/enterprises/$ENT/repos?access_token=$TOK&type=all&page=1&per_page=100") || echo "请求失败"
echo "$body" | jq -r 'if type=="array" then length else . end'
```

返回数组即成功，`length` 是仓库数；返回对象通常带 `message`（如 401 表示令牌无效或无企业权限），原样转述。

分页循环，落成 TSV（`full_name`、`ssh_url`、`html_url`）：

```bash
: > /tmp/repos.tsv
page=1
while :; do
  body=$(curl -sS --max-time 30 --retry 3 \
    "https://gitee.com/api/v5/enterprises/$ENT/repos?access_token=$TOK&type=all&page=$page&per_page=100") || break
  n=$(echo "$body" | jq 'length' 2>/dev/null) || break
  echo "$body" | jq -r '.[] | [ .full_name, (.ssh_url // ("git@gitee.com:" + .full_name + ".git")), (.html_url // "") ] | @tsv' >> /tmp/repos.tsv
  [ "$n" -lt 100 ] && break
  page=$((page + 1))
done
wc -l < /tmp/repos.tsv
```

`type=all` 别漏，否则私有仓库可能不出现；`per_page=100` 是上限，用"返回条数 < 100 即末页"判断结束。

拿到结果后**整理再展示**：给总数、按业务前缀分组或列前若干条，不要整段贴出几十行原始 TSV，除非用户要看全量。

## 步骤 3 · 确认是否拉取与目标位置

用 `ask_user_question` 确认三件事：

1. 拉全部、只拉部分、还是取消；
2. 目标目录，默认 `~/Code/<ENT>`，允许用户改；
3. 只拉部分时，让用户给仓库名，再用 `grep -F` 过滤出 manifest：

```bash
grep -F -f <(printf '%s\n' 'repo-a' 'repo-b') /tmp/repos.tsv > /tmp/selected.tsv
```

## 步骤 4 · 拉取

逐行处理，已存在的仓库做增量更新，不重复克隆：

```bash
DEST="$HOME/Code/$ENT"
mkdir -p "$DEST"
while IFS=$'\t' read -r full url _; do
  [ -n "$full" ] || continue
  name=${full#*/}
  if [ -d "$DEST/$name/.git" ]; then
    git -C "$DEST/$name" fetch --all --prune --quiet \
      && git -C "$DEST/$name" pull --ff-only --quiet \
      || echo "WARN $full"
  else
    git clone --quiet "$url" "$DEST/$name" || echo "FAIL $full"
  fi
done < /tmp/repos.tsv
```

仓库多时可用 4 路并发（BSD/macOS 的 `xargs` 没有 `-d`，必须用 NUL 分隔；`DEST` 要 export 才能被子进程读到，末尾的 `{}` 不能漏）：

```bash
export DEST="$HOME/Code/$ENT"
tr '\n' '\0' < /tmp/repos.tsv | xargs -0 -P 4 -I{} bash -c '
  read -r full url _ <<< "$1"
  [ -n "$full" ] || exit 0
  name=${full#*/}; d="$DEST/$name"
  if [ -d "$d/.git" ]; then git -C "$d" fetch --all --prune --quiet && git -C "$d" pull --ff-only --quiet
  else git clone --quiet "$url" "$d" || echo "FAIL $full"; fi' _ {}
```

完成后汇报：仓库数、总大小（`du -sh "$DEST"`）、失败或跳过的条目。

## 失败处理

| 现象 | 原因与做法 |
|---|---|
| `401` / `403` | 令牌无效、过期或没有该企业权限；换令牌，或确认目标是"企业"而非普通组织（组织接口是 `/api/v5/orgs/<name>/repos`） |
| `early EOF` / `unexpected disconnect` | 大仓库传输中断。单独重试该仓库，并加保活：`GIT_SSH_COMMAND='ssh -o ServerAliveInterval=15 -o ServerAliveCountMax=8' git clone ...` |
| clone 成功但没 HEAD | 上游是空仓库，正常，如实标注不要报失败 |
| 目标目录已存在且不是 git 仓库 | 跳过并交还用户决定，不要擅自删除 |
| 企业名含非法字符 | 只允许字母、数字、`_`、`.`、`-`，其余直接报错 |

## 安全与边界

- 令牌只存在于变量或内存，不写入 git remote、不写任何持久配置；命令输出里不要打印它。
- 批量克隆前看一眼磁盘余量（`df -h`），几十个仓库常见数 GB。
- `pull --ff-only` 是刻意的：宁可报"无法快进"，也不悄悄产生 merge commit。
