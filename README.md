# project-interview-intro

将项目文档转化为适配 **3-5 分钟面试口述**的结构化介绍。适用于 Claude Code 技能系统。

## 功能

- 解析项目文档（md、设计文档、代码分析报告等），提取业务背景、架构和技术栈
- 按固定模板生成口语化面试介绍：项目概述 → 技术栈 → 个人职责 → 核心难点 → 项目成果
- 当文档缺少个人职责信息时，主动提问引导补充
- 支持单项目 / 多项目批量生成

## 安装

将仓库克隆到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/llhuanhuan/project-interview-intro.git \
  ~/.claude/skills/project-interview-intro
```

或者手动下载 `SKILL.md` 放到 `~/.claude/skills/project-interview-intro/SKILL.md`。

## 使用

在 Claude Code 对话中提供项目文档路径，即可自动触发。例如：

> 帮我根据 docs/项目分析报告.md 生成一份面试口述介绍。我主要负责后端的调度模块和缓存层。

多项目批量：

> 我有两个项目需要准备面试介绍：docs/项目A.md 和 docs/项目B.md，帮我一起生成。

## 输出模板

每份介绍固定包含以下五个部分：

1. **项目概述** — 业务背景、规模、你的角色
2. **技术栈 & 架构** — 框架、中间件、架构设计
3. **我的职责与负责模块** — 个人承担的工作
4. **核心难点 & 解决方案** — 技术问题 → 排查思路 → 落地解法
5. **项目收获 & 优化成果** — 量化提升、技术成长
