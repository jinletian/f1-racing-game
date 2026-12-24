# 贡献指南 / 分支与报批流程

本项目为单页 HTML5 Canvas 游戏《F1 极速大奖赛》。为保证主线稳定，**任何代码改动都必须走「新分支 → Pull Request 报批 → 合并」流程，禁止直接推送到 `main`**。

## 版本与主线

- `main`：稳定可玩版本，对应 GitHub Release（语义化版本 `v1.0.0`、`v2.0.0` …）。
- 所有改动在独立分支完成，通过 PR 审查后方可合入 `main`。

## 分支命名

从最新的 `main` 创建分支，按改动类型命名：

| 类型 | 示例 |
|---|---|
| 新功能 | `feature/multi-track`、`feature/weather` |
| 问题修复 | `fix/ers-regen`、`fix/touch-layout` |
| 画面 / 音效 | `visual/night-race`、`audio/engine-samples` |
| 重构 / 工程化 | `refactor/split-modules` |
| 文档 | `docs/readme` |

```bash
git checkout main
git pull origin main
git checkout -b feature/你的改动名
```

## 开发与提交

1. 一次分支只做一件事，改动尽量小、便于审查。
2. 提交信息简洁明了，例如 `Add rain weather effect`。
3. 提交前自检：
   - 用浏览器实际打开 `index_v2.html` 试玩，确认没报错；
   - 若修改了 `<script>`，抽取脚本用 `node --check` 校验语法；
   - 不要提交 `.DS_Store`、临时文件、截图缓存。
4. 若基于 `index_v2.html` 开发，请保持原版 `index.html`（v1.0.0）不动，作为历史版本留存。

## 报批（Pull Request）

推送分支后，在 GitHub 上创建 PR，目标分支选 `main`，并填写：

- **改了什么**：一句话概述 + 关联 Issue（如 `Closes #3`）
- **怎么验证**：具体操作步骤、预期效果
- **截图 / 录屏**：涉及画面或 UI 时附上
- **影响范围**：是否影响现有存档、性能、移动端

提交后等待审批；审批通过再合并。未通过时按评审意见在同一分支继续修改并更新 PR。

## 合并与发版

合并后如需发布新版本：

1. 在 `main` 上打语义化标签，例如 `git tag -a v2.1.0 -m "..." && git push origin v2.1.0`
2. 在 GitHub 创建同名 Release，写清更新内容；版本号与已有 `v1.0.0` / `v2.0.0` 保持一致。

## 任务清单

可改进方向见 Issues 列表（含标签 `enhancement` 等）。想做哪一项，先认领对应 Issue，再开分支开发。
