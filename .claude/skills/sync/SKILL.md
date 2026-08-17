---
name: sync
description: >
  ip-allowlist 同步 skill。凡涉及完成一批任务、结束会话、提交并推送前必须加载。
  强制更新 plan + go build 验证 + git push，防止漏记录漏推送。**只在一批任务完成/会话结束时用，单个 bug 修复用轻量 commit，不加载本 skill。**
---

# sync — 同步 plan + push（重量级，一批完成/会话结束时用）

## 两级提交模型（重要，先理解）

| 动作 | 时机 | 做什么 | 花多少 |
|------|------|--------|--------|
| **轻量 commit** | 每修完一个 bug 立即 | `git add <文件` + `git commit` | 几秒，不碰 plan 不 push 不编译 |
| **sync**（本 skill） | 一批 bug 完成 / 会话结束 | 更新 plan + 编译验证 + push | 重，一次 |

**commit 后不需要立即 sync。** commit 已把改动持久化到 git，plan 更新靠「从 git log 反查」，不依赖当前会话记忆——所以关掉会话重开也不丢（见步骤 2）。

## 触发条件（比之前收窄）

以下情况才加载本 skill：
- 用户明确说"sync push""提交并推送""发版"
- 准备结束会话前
- **一批（2~3 个）bug 都 commit 完后**

**不要**：单个 bug 刚修完就 sync。只 commit，攒一批再 sync。

## 强制流程（不得跳过）

### 1. 确认所有改动已提交

```bash
git status
git log --oneline -8
```
- 有未 commit 的改动 → 先 commit（分文件精确 add）
- 本会话没改任何东西 / 全部已 commit 过 → **不需要 sync**，直接结束

### 2. 更新 plan 文件（从 git log 反查，不靠记忆）

**先发现遗漏**（跨会话也准）：
```bash
# 列出最近 commit 里的 bug id / 改动标识
git log --oneline -15 | grep -oE '#[0-9]+' | sort -u
# 列出 plan 变更日志已有的 bug id
grep -oE '#[0-9]+' plans/plan.md | sort -u
```
对比两份列表：**commit 里有但 plan 变更日志没有的 → 逐条补记**。这样新会话也能完整记录，不需要记得上上个会话改了啥。

再对照 CLAUDE.md 的 5 项硬性检查：
1. 完成的 `[ ]` → `[x]`
2. 新迁移 SQL → 追到迁移脚本表（本项目 JSON 持久化无 SQL，跳过）
3. 新接口/功能 → 追到「测试清单」
4. 更新 `plans/plan.md` 模块状态
5. 当天修复/故障/运维 → 追到「变更日志」（用第 2 步反查结果补）

> 漏掉等于撒谎。plan 是镜像，代码是真理。

### 3. 编译验证（编译不过禁止 push）

```bash
go build ./...
go vet ./...
gofmt -l .            # 应为空
bash -n deploy.sh     # 改过部署脚本时执行
```

任一步不通过 → **禁止 push**，修好再走 sync 流程。

### 4. Push

```bash
git push
```

### 5. 验证（按改动范围）

- 改 iptables 相关 → `IPAW_DRY_RUN=1 go run . -config config.example.yaml -data /tmp/test.json -bind 127.0.0.1:10443` 走防锁死用例
- 改前端/API → 本地起服务 curl 验证
- 改部署链路 → `bash -n deploy.sh` + 真机或 dry-run 走查

### 6. 最终确认

```bash
git status
# 预期: clean
```
