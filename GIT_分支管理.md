# Git 分支管理与上游同步指南

本仓库是 [oficcejo/tdx-api](https://github.com/oficcejo/tdx-api) 的 fork，采用「双远程 + 双主干」的分支模型。

## 1. 远程仓库

| 远程名 | 地址 | 说明 |
|-------|------|------|
| `origin` | https://github.com/delubee/tdx-api.git | 本仓库（fork），日常 push 目标 |
| `upstream` | https://github.com/oficcejo/tdx-api.git | 上游仓库，只 fetch 不 push |

```bash
# 查看/恢复远程配置
git remote -v
git remote add upstream https://github.com/oficcejo/tdx-api.git   # 仅首次
```

## 2. 分支模型

```
upstream/main ──sync──▶ main ──────────────▶ (稳定/部署)
                          │
                          ▼ merge
                        develop ───────────▶ (集成分支)
                          ▲
        feature/*、fix/* ─┘ (功能/修复分支，从 develop 拉出)
```

| 分支 | 用途 | 规则 |
|-----|------|------|
| `main` | 稳定分支 | 只接收「上游同步」和「develop 的已完成功能」，随时可部署 |
| `develop` | 集成分支 | 日常开发合入点，功能稳定后合入 `main` |
| `feature/xxx` | 新功能 | 从 `develop` 拉出，完成后合回 `develop` |
| `fix/xxx` | Bug 修复 | 从 `develop`（或 `main`，紧急修复）拉出，合回后同步到另一条主干 |

分支命名示例：`feature/futures-api`、`fix/kline-amount-zero`。

## 3. 从上游获取代码（sync）

建议每周或有大更新时执行一次，**在 `main` 上操作**：

```bash
git checkout main
git fetch upstream
git log --oneline main..upstream/main      # 先看上游新增了什么

# 保持线性历史：变基自己的提交到上游之上
git rebase upstream/main
# 如遇冲突：解决后 git add <文件> && git rebase --continue

git push origin main

# 同步到 develop
git checkout develop
git merge main
git push origin develop
```

> ⚠️ **已知冲突点**：上游仍跟踪 `web/data/database/*.db`（运行时缓存），
> 本仓库已通过 `.gitignore` 解除跟踪。若上游修改了这两个文件产生
> modify/delete 冲突，**保留删除**：
> `git rm web/data/database/*.db && git rebase --continue`

## 4. 分支开发流程

```bash
# 1. 从 develop 拉功能分支
git checkout develop
git pull origin develop
git checkout -b feature/futures-api

# 2. 开发 + 提交
git add -A
git commit -m "feat: 新增期货行情 API"

# 3. 完成后合回 develop（本地合并，保持简单）
git checkout develop
git merge --no-ff feature/futures-api      # 保留分支合并记录
git push origin develop
git branch -d feature/futures-api

# 4. 功能完整后发布到 main
git checkout main
git merge --no-ff develop
git push origin main
```

紧急修复（只影响 `main`）：

```bash
git checkout main
git checkout -b fix/xxx
# 修复、提交
git checkout main && git merge --no-ff fix/xxx && git push origin main
git checkout develop && git merge fix/xxx && git push origin develop   # 回灌 develop
```

## 5. 向上游提交贡献（可选）

fork 模型下向 `oficcejo/tdx-api` 提 PR：

```bash
git checkout -b feature/xxx develop
# 开发完成后
git push origin feature/xxx
# 在 GitHub 上从 delubee/tdx-api:feature/xxx 向 oficcejo/tdx-api:main 发起 Pull Request
# 被合并后，按第 3 节流程 sync 回本地
```

> 注意：向 develop 同步上游前，PR 分支应基于 `upstream/main` 而非 develop，
> 可先 `git rebase upstream/main` 整理历史。

## 6. 日常注意事项

- **运行时产物不入库**：`web/data/database/*.db`、`*.exe` 已加入 `.gitignore`。
  服务每次启动会重建 db 缓存，属正常现象。
- **同步前先停服务**：`go run .` 进程会锁住 db 文件，rebase/checkout 涉及这些
  文件时可能报 `Unable to unlink`，先停掉服务再操作 git。
- **推送前自检**：`git status -s` 确认无意外改动；`git log --oneline origin/main..main` 确认待推送提交。
