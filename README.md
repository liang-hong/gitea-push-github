# Gitea → GitHub 自动推送镜像管理（零 CI 方案）

**注意：本仓库完全由AI生成，使用deepseek:deepseek-v4-flash模型和vscode cline插件。仓库仅在个人使用场景和平台（Ubuntu 20.04 x64）正常部署运行，不适用且未验证团队和生产环境使用稳定性**

基于 **Gitea 官方 Push Mirror + GitHub 官方 API** 的自动化备份方案，**不需要任何 CI/CD 组件**：

- **持续性同步**：Gitea 原生 Push Mirror（`sync_on_commit`）负责，配置好后每次 `git push` 到 Gitea 即时自动同步到 GitHub，并带定时兜底；
- **初始化自动化**：本仓库的 `sync/gitea_github_sync.py`（幂等）在服务器上运行，通过 **cron 定期全量扫描** 或 **Gitea post-receive hook** 为新仓库自动完成“GitHub 建库 + 配置 Push Mirror”；
- **凭据本地化**：GitHub PAT 与 Gitea API Token 只保存在服务器本地 `~/.config/gitea-push-github/gitea-push-github.env`（权限 600），绝不写入任何仓库。

> 为什么不需要 CI：镜像同步本身完全由 Gitea Push Mirror 完成；脚本只做幂等的“初始化/状态收敛”，cron 或 post-receive hook 足够，无需常驻服务。详见[与 CI 方案的对比](#7-与-ci-方案的对比)。
>
> 本仓库即该方案的实现：说明文档、同步工具、hook/cron 模板与单元测试。需求背景与演进见 [`CONTEXT.md`](CONTEXT.md)。

## 目录

1. [背景与目标](#1-背景与目标)
2. [整体架构](#2-整体架构)
3. [工作原理与默认行为](#3-工作原理与默认行为)
4. [仓库结构](#4-仓库结构)
5. [部署与使用](#5-部署与使用)
6. [同步工具说明](#6-同步工具说明)
7. [与 CI 方案的对比](#7-与-ci-方案的对比)
8. [测试场景](#8-测试场景)
9. [本地测试](#9-本地测试)
10. [安全注意事项](#10-安全注意事项)
11. [参考资料](#11-参考资料)

## 1. 背景与目标

**手动流程的痛点**：每新建一个仓库，都要在 GitHub 手工建库、进入 Gitea 仓库设置、填写 Push Mirror 地址并粘贴 Token，重复且易错。

**目标流程**：

| 步骤 | 操作 |
| ---- | ---- |
| 1 | 在 Gitea 创建仓库，按需在 orphan 分支 `sync-config` 根目录添加 `.github-sync.yml`（默认不受管理） |
| 2 | `git push` 到 Gitea |
| 3 | cron 扫描或 post-receive hook 触发：按配置执行（建 GitHub 库 / 配置 Push Mirror / 停用 / 删除） |
| 4 | 之后每次 push，Gitea Push Mirror 自动同步到 GitHub（无需任何 CI） |

**默认行为（缺配置即 disable）**：

- 所有仓库默认 **disable**（缺配置或未写 `state`：删除匹配的 Push Mirror、保留 GitHub 仓库）；只有显式 `github.state: enable` 的仓库才会同步；
- GitHub 云端仓库默认**私有**（`private: true`），需要公开时显式设置 `private: false`。

## 2. 整体架构

```text
开发者 PC
   │  git push
   ▼
Gitea（本地主仓库）
   │
   ├── post-receive hook（可选）：push 后即时调用 sync 脚本
   │
   └── Push Mirror（sync_on_commit，Gitea 原生）── 每次 push 即时同步
         │
         ▼
      GitHub 云端仓库（默认私有）

服务器定时任务（可选）：
  cron 每天一次 ──► sync/gitea_github_sync.py 全量扫描（幂等）
                        │  GitHub 官方 API：检查/创建/收敛仓库
                        │  Gitea 官方 API：检查/创建/删除 Push Mirror
                        └─ 凭据只读自 ~/.config/gitea-push-github/gitea-push-github.env
```

| 组件 | 职责 |
| ---- | ---- |
| Gitea | 本地主仓库，推送入口，Push Mirror 的执行方（同步主干） |
| GitHub | 云端备份 / 分发镜像（默认私有） |
| sync 脚本（`sync/`）| 幂等状态收敛：建 GitHub 库 + 配 Push Mirror + 删 Mirror + 收敛可见性与默认分支 |
| cron / post-receive hook | 初始化触发源（无需常驻服务） |
| 本地凭据文件 | 集中存放 GitHub PAT 与 Gitea API Token（服务器上，不在仓库中） |

## 3. 工作原理与默认行为

**同步主干**：配置好 Push Mirror 的仓库，Gitea 在每次 push 后立即同步（`sync_on_commit`），并默认每 8 小时兜底一次。这是 Gitea 原生能力，与任何 CI 无关。

**状态收敛（幂等 ensure）**：脚本对单个仓库执行：

1. 读取 **orphan 分支 `sync-config`** 根目录的 `.github-sync.yml`（固定分支/位置/文件名，经 Gitea API）；
2. 该分支不存在或文件缺失 → 按 **disable** 处理（不报错），与代码分支数量、内容无关；
3. `state: enable` → 检查/创建 GitHub 仓库并**收敛可见性**（PATCH）、按配置**收敛默认分支**（Gitea + GitHub PATCH）、**description 与 Gitea 一致**，检查/创建 Push Mirror；
4. `state: suspend`（`disable` 同义）→ 删除指向本方案 GitHub 仓库的 Push Mirror（保留 GitHub 仓库，停止更新）；
5. `state: remove` → 先删匹配的 Push Mirror，成功后再删同名 GitHub 仓库（不存在视为成功；`full_name` 不一致则拒绝删除）；
6. 缺失配置 / 未写 `state` → 默认 disable：删除匹配的 Push Mirror，保留 GitHub 仓库；
7. GitHub Token 无效/过期（401）→ 删除该仓库 Push Mirror、SMTP 邮件提醒（可选配置，**只发一次**）、**不动云端 GitHub 数据**；更新凭据后下次运行自动重建。

**触发方式**（任选或并用）：
- cron 全量扫描：新仓库最多延迟一个 cron 周期；
- post-receive hook：push 后即时处理该仓库。

**声明式配置**：仓库行为完全由 `.github-sync.yml` 的 `state` / `private` / `default_branch` 决定，无需改动脚本。

## 4. 仓库结构

```text
gitea-push-github/
├── CONTEXT.md                       # 需求背景与方案演进文档
├── README.md                        # 本说明文档
├── .gitignore
├── sync/
│   └── gitea_github_sync.py         # 幂等状态收敛工具（GitHub 官方 API + Gitea 官方 API）
├── templates/
│   └── post-receive.sh              # Gitea post-receive hook 模板（按需即时处理）
├── examples/
│   ├── github-sync.yml              # 仓库级同步配置示例（默认不受管理）
│   └── crontab.txt                  # cron 定期全量扫描示例
└── tests/
    └── test_sync.py                 # 同步工具单元测试（mock HTTP）
```

## 5. 部署与使用

部署与后续修改的所有步骤都在本章，按顺序执行即可。

### 5.1 准备本地凭据文件

GitHub Token 与 Gitea API Token **只保存在服务器本地固定位置**，绝不写入任何仓库。申请步骤见下文「5.3 申请 Token」。

```bash
mkdir -p ~/.config/gitea-push-github
chmod 700 ~/.config/gitea-push-github
touch ~/.config/gitea-push-github/gitea-push-github.env
chmod 600 ~/.config/gitea-push-github/gitea-push-github.env
```

文件内容（`KEY=VALUE`，支持 `#` 注释）：

```bash
# ---- GitHub 云端账号 ----
GITHUB_USERNAME=octocat
GITHUB_TOKEN=github_pat_xxxx

# ---- 本地 Gitea ----
GITEA_API_URL=https://git.example.com
GITEA_TOKEN=xxxx

# ---- 可选：SMTP 邮件提醒（GitHub Token 过期时通知）----
SMTP_HOST=smtp.qq.com
SMTP_PORT=465
SMTP_USER=xxx@qq.com
SMTP_PASSWORD=SMTP授权码
SMTP_FROM=xxx@qq.com
MAIL_TO=xxx@qq.com
```

SMTP 字段全部可选：未配置时 Token 过期只记日志不发邮件。QQ 邮箱需先在网页开启 SMTP 服务并生成授权码（非登录密码），端口 `465`（SSL）或 `587`（STARTTLS）。

### 5.2 仓库内同步配置 `.github-sync.yml`

每个仓库在 **orphan 分支 `sync-config` 的根目录**放一个 `.github-sync.yml`（固定分支/文件名/位置，其他位置无效）声明自己的推送策略。该分支只有一个根提交、只含此文件，与代码分支互不相干；配置会随 Push Mirror 推到 GitHub（不要放密钥）。

创建/更新该分支（在仓库内执行，不会带入代码历史）：

```bash
git checkout --orphan sync-config
git rm -rf .
printf 'github:\n  state: enable\n' > .github-sync.yml
git add .github-sync.yml
git commit -m "chore: add github sync config"
git push origin sync-config
```

```yaml
# 仓库级 Gitea -> GitHub 同步配置
github:
  state: enable    # enable / suspend / disable / remove；默认 disable（等同 suspend）
  private: true    # GitHub 云端仓库可见性（创建时生效，之后每次收敛也生效）；默认 true
  default_branch: no-ci  # 可选；同时设置 Gitea 与 GitHub 云端仓库默认分支（未配置则不改动）
```

`state` 语义：

| state | 行为 |
| ---- | ---- |
| `enable` | 创建/补齐：GitHub 无同名仓库则创建（默认私有，**description 与 Gitea 一致**）；已存在则按配置**收敛可见性/默认分支/描述**（PATCH，Gitea 侧同步默认分支）；Push Mirror 缺失则创建（保留已存在者） |
| `suspend` | 停止更新：删除指向本方案 GitHub 仓库的 Gitea Push Mirror；GitHub 仓库保留不删 |
| `disable` | 同 `suspend`：删除匹配的 Push Mirror；没有对应 GitHub 仓库也不创建、不修改 |
| `remove` | 彻底退出：先删除匹配的 Gitea Push Mirror，成功后再删除同名 GitHub 仓库（不可逆） |

规则：

- 缺少本文件、无 `github` 段或未写 `state` → **默认 disable**：删除匹配的 Push Mirror、保留 GitHub 仓库、**不报错**；
- `disable` 与 `suspend` 同义，也是缺配置时的默认行为；
- `state` 为其他任何值（如 `foo` / `true`）→ **脚本报错，退出码 1**；
- `remove` 的硬约束：必须先成功删除 Push Mirror 才动 GitHub；GitHub 仓库 404 视为已删除；200 时校验 `full_name` 与 `{owner}/{repo}` 一致，不一致则拒绝删除并退出 1；
- **只读 `sync-config` 分支**：代码分支上的 `.github-sync.yml` 不再读取；该分支或文件不存在 → 按 disable 处理（不报错）；
- 可见性：公开仓库 + 配置 `private: true` → 自动改回私有；私有仓库改公开需显式 `private: false`，脚本会打印警告；
- `default_branch`（可选）：**同时设置 Gitea 与 GitHub** 云端仓库默认分支；仅 `state=enable` 时生效；GitHub 侧需该分支已同步到 GitHub（否则本次跳过并警告，镜像同步后下次运行生效）。分支参数为空时按 git 常见默认主分支名处理（优先 `main`，其次 `master`）。
- **Token 过期自动处理**：`enable` 时先校验 GitHub Token（`GET /rate_limit`）；无效/过期（401）→ 删除该仓库 Push Mirror、SMTP 邮件提醒（需 SMTP 配置）、**不动云端 GitHub 数据**，退出码 1；**提醒只发一次**（状态记录于 `~/.local/state/gitea-push-github/token_expired`，token 恢复有效后自动清除，下次过期再提醒）；更新 `.env` 后下次运行自动重建 Push Mirror。

### 5.3 申请 Token（GitHub / Gitea）

#### 5.3.1 GitHub：Fine-grained Token

操作步骤：

1. 登录 GitHub → 右上角头像 → **Settings**；
2. 左下角 **Developer settings** → **Personal access tokens** → **Fine-grained tokens**；
3. 点 **Generate new token**；
4. 填写字段：
   - **Token name**：如 `gitea-push-github`；
   - **Expiration**：建议较短（如 90 天，到期后到本文件更新 Token）；
   - **Resource owner**：选你自己的账户；
   - **Repository access**：选 **All repositories**——本方案会为以后**新建**的仓库在 GitHub 建库，选 Selected repositories 则新建仓库不在访问范围内，需手动逐个添加；
5. **Repository permissions** 勾选：
   - **Administration** → **Read and write**（创建仓库、修改可见性必需）；
   - **Contents** → **Read and write**（向 GitHub push 代码必需；Metadata read 自动附带）；
6. 点 **Generate token** → **立即复制**：令牌**只显示一次**，关闭页面后无法再查看。

注意：

- 仓库不在 Fine-grained Token 访问范围内时，API 会返回 404/403，脚本按对应状态报错；
- 权限不足（如 Administration 缺 write）时，创建仓库/修改可见性会失败，脚本打印 HTTP 错误并退出 1。

#### 5.3.2 Gitea：API Token

操作步骤：

1. 登录 Gitea → 右上角头像 → **设置（Settings）**；
2. 左侧菜单 **应用（Applications）**；
3. 「生成新令牌（Generate New Token）」区块，填写令牌名称（如 `gitea-push-github`）；
4. 权限勾选 **repository：write**（即 `write:repository`）与 **user：read**（即 `read:user`）——`read:user` 为 **cron 全量扫描**列出仓库所必需；仅用 post-receive hook 单仓库模式可只勾 `write:repository`；
5. 点 **生成令牌** → **立即复制**：令牌**只显示一次**。

### 5.4 初始化自动化（二选一或并用）

**方式一：cron 全量扫描**（推荐默认）

```bash
# 先建日志目录（仅一次；~/.local 为 XDG 用户目录）
mkdir -p ~/.local/log

# crontab -e 追加（见 examples/crontab.txt；替换 <owner> 与脚本绝对路径）
0 3 * * * /usr/bin/python3 /path/to/gitea-push-github/sync/gitea_github_sync.py --repo-owner <owner> >> ~/.local/log/gitea-push-github.log 2>&1
```

全量扫描仅用于初始化（建 GitHub 库 + 配 Push Mirror），已配置好的仓库由 Gitea Push Mirror 即时同步，故每天一次（凌晨 3 点）即可；新仓库创建后最多延迟一个 cron 周期自动完成，如需即时初始化可给该仓库配 post-receive hook（见方式二）。幂等，重复运行无副作用；空/归档/镜像仓库自动跳过。

**方式二：post-receive hook**（push 后即时处理）

在目标仓库 Gitea **设置 → Git Hooks → post-receive** 粘贴 `templates/post-receive.sh` 并替换占位符：

```bash
exec /path/to/gitea-push-github/sync/gitea_github_sync.py \
  --repo-owner "$GITEA_REPO_USER_NAME" \
  --repo-name "$GITEA_REPO_NAME" \
  --credentials /home/<user>/.config/gitea-push-github/gitea-push-github.env \
  >> ~/.local/log/gitea-push-github.log 2>&1
```

> 先执行 `--dry-run` 预览：`python3 sync/gitea_github_sync.py --repo-owner <owner> --dry-run`（单仓库加 `--repo-name`），只打印将执行的动作，不实际创建/删除/修改。

### 5.5 启用 / 修改 / 停用

所有操作都在目标仓库的 `sync-config` 分支改 `.github-sync.yml` 并 push 即可（无需改脚本）：

```bash
git checkout sync-config
# 编辑 .github-sync.yml（state: enable 并按需调整 private）
git commit -m "chore: set github sync state to enable"
git push origin sync-config
```

> 从旧版（配置放在代码分支）迁移：先在 `sync-config` 提交与旧配置**相同**的内容（旧脚本要求全部分支一致，因此提前加分支不会破坏旧逻辑），再部署新脚本，最后删除代码分支上的旧配置。

- **启用**：`state: enable` → push 后（hook/cron）GitHub 自动建库（默认私有）、Push Mirror 自动配置、可见性收敛；
- **停止更新**：`state: suspend`（`disable` 同义）→ push 后脚本删除该仓库的 Gitea Push Mirror，GitHub 仓库保留不删；
- **退出并删除云端仓库**：`state: remove` → push 后脚本先删该仓库的 Gitea Push Mirror，成功后再删除同名 GitHub 仓库；GitHub 仓库不存在视为成功，`full_name` 与配置不一致则拒绝删除；
- **退出但保留云端仓库**：`state: suspend` / `disable`；或删除 `.github-sync.yml`（默认 disable：删除 Push Mirror，保留 GitHub 仓库）；
- **警告**：`remove` 会删除 GitHub 云端仓库且**不可逆**（个人账号 90 天内可尝试恢复，fork 不恢复）；执行前确认仓库名并做好备份；
- **修改可见性**：改 `private` 后 push，`enable` 状态下脚本会 PATCH 收敛；
- **修改默认分支**：改 `default_branch` 后 push，`enable` 状态下脚本会同时 PATCH Gitea 与 GitHub 的默认分支；
- **修改描述**：改 Gitea 仓库 description 后 push，`enable` 状态下脚本会把 GitHub 的 description（About）收敛为一致；
- **验证**：查看脚本日志（`~/.local/log/gitea-push-github.log`）与 Gitea 仓库“推送镜像”设置页。

## 6. 同步工具说明

`sync/gitea_github_sync.py` 是唯一的自定义逻辑，实现“GitHub 镜像”的幂等状态收敛。

**输入**：`--repo-owner`（缺省取 `GITEA_REPO_USER_NAME` / `CI_REPO_OWNER`）、可选 `--repo-name`（缺省遍历全部仓库）、可选 `--credentials` 与 `--dry-run`。

**执行流程**（`state=enable` 时）：

| 步骤 | 动作 | 幂等判定 |
| ---- | ---- | -------- |
| 1 | 读取 `sync-config` 分支 `.github-sync.yml` | 分支/文件缺失 → 按 disable 处理（不报错）；`state` 非法 → 报错（退出码 1） |
| 2 | GitHub `GET /repos/{owner}/{repo}` | 200 已存在：`private` 与配置不一致 → PATCH 收敛；404 进入创建 |
| 3 | GitHub `POST /user/repos` | 仅当第 2 步返回 404 时执行；`private` 取配置（默认 `true`） |
| 4 | GitHub `PATCH /repos/{owner}/{repo}` | 仅当第 2 步 200 且可见性、默认分支或 description 与配置/Gitea 不一致时执行 |
| 5 | Gitea `PATCH /repos/{owner}/{repo}` | 配置了 `default_branch` 且与 Gitea 当前默认分支不一致时执行 |
| 6 | Gitea `GET .../push_mirrors` | 列表含目标地址即视为已存在 |
| 7 | Gitea `POST .../push_mirrors` | 仅当第 6 步未命中时执行 |

**Push Mirror 参数**：`remote_address = https://github.com/{github_username}/{repo}.git`，`sync_on_commit = true`，`interval = 8h0m0s`（定时兜底）。

**`state=suspend` 时**：Gitea `DELETE .../push_mirrors/{remote_name}`，仅删除 `remote_address` 精确匹配的 Push Mirror；GitHub 仓库不动。

**`state=remove` 时**：同一 `DELETE .../push_mirrors/{remote_name}` 先执行，失败则终止且不动 GitHub；成功后 `GET /repos/{owner}/{repo}`，404 视为已完成，200 校验 `full_name` 与 `{owner}/{repo}` 一致后 `DELETE`（204/404 均视为成功）；`--dry-run` 只打印不删除。

**退出码**：`0` 成功（含 disable 时无匹配 Mirror、remove 时 GitHub 仓库不存在）、`1` 失败（含 `state` 非法、`full_name` 不匹配、Push Mirror 删除失败）；全量模式汇总所有仓库，存在失败时返回 `1`。

## 7. 与 CI 方案的对比

| 维度 | 本方案（零 CI） | CI 方案（Woodpecker / Gitea Actions） |
| ---- | ---- | ---- |
| 持续性同步 | Gitea Push Mirror 原生（即时 + 定时兜底） | 同样依赖 Gitea Push Mirror 或镜像推送 |
| 初始化触发 | cron 扫描 / post-receive hook | CI 在 push 事件后运行 |
| 常驻组件 | 无（cron 一行） | CI server/agent/runner |
| 失败可见性 | Gitea“推送镜像”设置页 + 脚本日志 | CI 流水线日志 |
| 自研代码 | 单个幂等脚本 | 脚本 + workflow 模板 |
| 运维成本 | 最低 | 较高 |

## 8. 测试场景

| 场景 | 预期结果 |
| ---- | -------- |
| 新仓库，`state: enable` | GitHub 自动建库（默认私有），Push Mirror 自动创建 |
| 仓库无 `.github-sync.yml`、无 `github` 段或未写 `state` | 默认 disable：删除匹配的 Push Mirror，保留 GitHub 仓库，不报错 |
| `state: disable` | 同 `suspend`：删除匹配的 Push Mirror，保留 GitHub 仓库 |
| `state: remove` | 先删 Push Mirror，再删同名 GitHub 仓库；GitHub 库不存在也成功；`full_name` 不匹配则报错退出 1 |
| `state: suspend` | 删除匹配的 Gitea Push Mirror，保留 GitHub 仓库 |
| 无 `sync-config` 分支或该分支无配置文件 | 按 disable 处理（删匹配 Mirror，保留 GitHub 仓库），不报错 |
| 代码分支上有旧配置但 `sync-config` 无 | 旧配置被忽略，按 disable 处理 |
| `state` 为非法值（如 `foo` / `true`） | 报错，退出码 1 |
| 已存在仓库可见性与配置不一致（`enable`） | PATCH 收敛可见性；公开改私有自动，私有改公开需显式 `private: false` 并打印警告 |
| 配置 `default_branch`（分支已同步） | PATCH 设置 Gitea 与 GitHub 默认分支 |
| 配置 `default_branch`（分支尚未同步） | GitHub 侧本次跳过并警告；Gitea 侧照常设置，镜像同步后下次运行生效 |
| `--dry-run` | 只打印将执行动作，不实际创建/删除/修改 |

## 9. 本地测试

无需真实凭据与网络，单元测试通过 mock HTTP 覆盖全部逻辑：

```bash
python3 -m unittest discover -s tests -v
```

## 10. 安全注意事项

- **凭据本地化**：GitHub PAT 与 Gitea API Token 只保存在服务器本地 `~/.config/gitea-push-github/gitea-push-github.env`（权限 600）；脚本不打印、不落盘、不进仓库；
- `.gitignore` 已忽略 `*.env` / `.env`，防止误提交；
- 遵循最小权限：GitHub Token 仅授予本方案所需 scope；Gitea Token 勾选 `read:user` + `write:repository`（`read:user` 供 cron 全量扫描，`write:repository` 供镜像管理）；
- post-receive hook 内容存于 Gitea 数据库（非仓库文件）；建议使用绝对路径与日志重定向；
- **破坏性边界**：`enable` 只创建/补齐与收敛；`suspend`/`disable`（含缺配置默认）只删匹配的 Push Mirror；仅 `state: remove` 会删除 GitHub 云端仓库，且必须先成功删除 Push Mirror 并通过 `full_name` 校验。

## 11. 参考资料

- [Gitea Mirror Repository（官方文档，含 push mirror 与 post-receive hook 说明）](https://docs.gitea.com/usage/repository/repo-mirror)
- [Gitea API 文档](https://docs.gitea.com/api/1.27)
- [GitHub REST API](https://docs.github.com/en/rest)
- [GitHub CLI（gh）](https://cli.github.com/manual/gh_repo_create)
- [Gitea 官方二进制安装](https://docs.gitea.com/zh-cn/installation/install-from-binary)
