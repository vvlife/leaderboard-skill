# Leaderboard Skill — AI 产品打榜工具

## 这是什么

一个 opencode Skill，**自动分析你的项目 → 分类 → 批量提交到 6 个 AI 产品排行榜/目录平台**，帮你提升产品的曝光和排名。

## 支持的打榜平台

| # | 平台 | 覆盖范围 | 提交方式 |
|---|---|---|---|
| 1 | **AICPB** (aicpb.com) | 全球 AI 产品排名 | ✅ REST API 自动提交 |
| 2 | **ClawHub** (clawhub.ai) | OpenClaw 技能市场（44K+ 技能） | ✅ CLI 自动发布 |
| 3 | **AIProductHub** (aiproducthub.cn) | AI 产品目录（1000+ 产品，32万月访问） | 📧 直接显示邮件内容 |
| 4 | **SkillHub** (skills.aiproducthub.cn) | AI Skills/Agents/Plugins 平台 | 📧 直接显示邮件内容 |
| 5 | **AIGCRank** (aigcrank.cn) | 中文 AI 应用排行榜 | 📋 流量自动收录 |
| 6 | **DataLearner** (datalearner.com) | AI 模型评测排行榜 | 📋 手动提交 |

## 快速使用

在 opencode 中对 AI 说：

| 你说 | 它会做什么 |
|---|---|
| "**帮我打榜**" | 自动分析当前目录 → 分类 → 批量提交到所有适用平台 |
| "**批量打榜**" | 一键执行全部提交流程 |
| "**提交到 ClawHub**" | 执行 clawhub skill publish |
| "**查提交记录**" | 显示 `.leaderboard-submissions.json` |
| "**promote my product**" | 英文触发词，效果同上 |

## 自动分类逻辑

| 检测到 | 分类 | 提交到 |
|---|---|---|
| `SKILL.md` | AI Skill | AICPB + ClawHub + AIProductHub + SkillHub |
| `package.json` + `index.html` | Web App | AICPB + AIProductHub |
| `.pth` / `.h5` / `model.py` | AI Model | AICPB + DataLearner |
| 以上皆非 | AI Product | AICPB + AIProductHub |

## 安装位置

```
~/.opencode/skills/leaderboard-skill/
├── SKILL.md    # 打榜指令（opencode 加载）
├── README.md   # 本文件
```

## AICPB 提交示例

已验证 `leaderboard-skill.vercel.app` 提交成功（ID: 81、ID: 82，审核中）。

## 依赖

- ClawHub 发布需要：GitHub 账号 + `npm i -g clawhub`
- AICPB 提交需要：邮箱（用于审核联系）

## 参考

- AICPB: https://www.aicpb.com/zh/submit
- ClawHub Docs: https://docs.openclaw.ai/clawhub
- AIProductHub: https://aiproducthub.cn
