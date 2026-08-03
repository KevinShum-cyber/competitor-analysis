# 竞品分析 skill · 档案制 + 痛点坐标系

一个给 AI 助手(Claude Code / Cursor / WorkBuddy / Codex 等)用的竞品分析方法论 skill。

## 它解决什么问题

市面上的竞品分析 skill 大多是"一次性报告":AI 收集资料 → 输出一份 SWOT/特征矩阵报告 → 结束。
这套方法的思路不同:**竞品分析是持续运转的情报系统,不是一次性作业。**

- 每个竞品一份独立档案(18+ 维统一格式),新材料来了只更新对应维度,不重写整份;
- 以"你自家用户痛点 P1–Pn"为统一坐标系,让所有竞品在同一张矩阵里打覆盖标记,并据此排出"谁最值得盯"的相关性排序;
- 数据带可靠性标注 + 素材分层,防止数字在文档间漂移过期;
- **失败/停更案例与在营产品同等建档**——反面教材往往比在营竞品更值钱;
- 每条分析必须落地成"它改变了我们什么判断 / 下一步做什么",不做竞品百科。

## 安装

把整个 `competitor-analysis/` 文件夹放到对应目录:

| 助手 | 目录 |
|---|---|
| Claude Code | `~/.claude/skills/competitor-analysis/` |
| Cursor | `.cursor/skills/competitor-analysis/`(项目内) |
| WorkBuddy | `~/.workbuddy/skills/competitor-analysis/` |
| Codex | `~/.codex/skills/competitor-analysis/` |

放好后重启会话即可。无需任何 API key 或系统依赖。

### 从 GitHub 直接安装(最省事)

```bash
# 方式一:用 Vercel skills CLI 一键安装(装到 ~/.agents/skills/)
npx skills add KevinShum-cyber/competitor-analysis

# 方式二:直接下载仓库 zip,解压后把 competitor-analysis/ 文件夹复制到上面的对应目录
git clone https://github.com/KevinShum-cyber/competitor-analysis.git
```

仓库地址:https://github.com/KevinShum-cyber/competitor-analysis

## 使用

对 AI 说一句话即可触发,例如:

- "帮我做竞品分析:我们要做的产品是 XXX,目标用户是 YYY"
- "分析一下 A 和 B 这两个产品"
- "竞品调研:这个行业里都有谁,谁最值得盯"
- "帮 XX 产品建竞品档案"

AI 会按七个阶段执行:**① 定目标 → ② 建痛点坐标系 → ③ 识别五类竞品 → ④ 逐家建档 → ⑤ 横切对比(覆盖矩阵+相关性排序) → ⑥ 深度提炼(模式/定价/规律) → ⑦ 行动输出(启示/决策/battle card)**,并持续迭代(素材分层 + 更新日志 + 季度复盘)。

## 文件结构

```
competitor-analysis/
├── SKILL.md                        ← 主指令:哲学 + 七阶段工作流 + 质量红线
├── references/
│   ├── competitor-profile-template.md   ← 竞品档案模板(建档用)
│   ├── pain-point-matrix.md             ← 痛点坐标系与覆盖矩阵怎么建
│   └── report-outline.md                ← 汇总报告结构 + battle card 模板
└── README.md                       ← 本文件
```

## 设计来源

- **档案制 / 痛点坐标系 / 覆盖矩阵与相关性排序 / 素材分层 / 失败案例建档 / 启示落地**:提炼自一个 Dating App 创业项目的竞品研究方法论(在 13 份真实竞品档案上实战验证)。
- **目标先行 / 五类竞品集 / SWOT·五力·PESTEL / 定位图 / battle card / 引用规范**:吸收自社区主流竞品分析 skill(Competitor Analyst、Startup Competitors、Business Competitor Analysis 等)与经典商业框架。
