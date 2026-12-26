---
name: verify
description: End-to-end self-verification skill adapted from Boris Cherny's 10M-view Claude Code workflow. Always run before claiming a task or change is done.
user-invocable: true
---

# Verify Skill（端到端自检技能 · 通用版）

> **核心铁律**：不要只看代码“感觉没问题”就交差！必须像挑刺的真实用户一样，把编译、实机运行、边界参数和界面截屏全走一遍，故意往死里折腾，把报错全修完再汇报。

## 执行步骤（按项目类型自动匹配）
1. **真实构建与单测**：
   - 运行项目真实构建命令（如 `npm run build` / `bun run build` / `pytest` / `cargo check`），构建不过严禁继续。
2. **模拟真人故意搞破坏（Edge-Case Stress Test）**：
   - 启动真实运行环境（本地服务 / 浏览器 / 模拟器 / CLI / Docker 容器）；
   - 故意喂入**奇怪输入、超长/空值输入、连续点击两遍、操作中途按取消（Escape / Ctrl-C）、关闭开关或断网重连**；
   - 如果是网页或 App 界面，必须真实打开页面点击核心路径并截图自检，严禁盲猜排版正常。
3. **如实汇报证据**：
   - 明确列出：你跑了哪几条命令 / 点了哪些路径 / 看到什么实际输出；
   - 只要有一项未通过，直接贴出原始报错并原地修完再重测，绝不糊弄通过。
