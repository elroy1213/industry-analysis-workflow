# Industry Analysis Workflow

新材料行业结构化分析工作流 Skill for OpenClaw/QClaw。

## 版本
- v0.1 — 初步稳定（待 3-5 行业验证）
- 生成日期：2026-04-30

## 适用范围

**强适用**：覆铜板、锂电池四大材料、半导体材料、显示材料、工程塑料、复合材料、高温合金、磁性材料、光伏辅材

**不适用**：软件/SaaS/互联网平台/消费品/服务业/生物医药/教育

## 安装

```bash
# 在 OpenClaw/QClaw 中安装
openclaw skills install industry-analysis-workflow.skill
```

## 使用

当 Skill 安装后，只需说：

> "帮我分析覆铜板行业"

或

> "用行业理解工作流分析锂电池正极材料"

## 工作流概述

5阶段结构化分析：

1. **Phase 1** — 源可获得性扫描
2. **Phase 2** — 通用切法 5 条
3. **Phase 3** — 自检三问
4. **Phase 4** — 新材料专属切法（条件触发）
5. **Phase 5** — Sanity Check + 行业地图输出

详见 `SKILL.md`

## 输出物

```
~/Desktop/行业底座/{行业名}/
├── 01-行业地图-v1.md       主文档
├── 02-源清单.csv           审计用
├── 03-决策日志.md          每Phase的exit code
└── 04-数据缺口.md          next step清单
```

## License

MIT
