# SportsWise 开发交接

## 接手入口

从 README.md 的验证段和 docs/ 验收资料开始。app/ai_planning.py 生成计划，app/planning_policy.py 约束生成策略，计划质量、后台任务和动作教学分别有专门模块。

## 延续的产品决定

程序校验失败直接进入修订；最终草案通过独立评审后才开放预览。长任务需展示阶段、耗时和失败原因，并在切回页面时刷新。

## 验证

安装 requirements-dev.txt 对应依赖后运行 `python -m pytest -q` 和 `node --test tests/ui.test.cjs`。改计划内容再使用 docs/ 中的专项计划与训练者样本复核。

## 续接记录 · 2026-12-10

最近的生成进度与修订优化已做本地回归，上次记录尚未部署。核对当前分支与 main，再衡量真实生成耗时。

开工先看当前分支、`git status --short` 和最近提交。完成一轮后更新本节，记下已验证的版本、命令、部署状态和待处理项。
