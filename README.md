# FinAISec

金融 AI 安全与 AI 治理的开源共创合集。面向银行、央国企和金融机构，提供可以直接交给 AI Agent 使用的访谈式共创包，以及配套的治理架构图、制度模板、流程模板和交付标准。

合集下面每个子目录是一个独立项目，共用本目录的行为准则、贡献指南、安全说明和许可证。

## 项目清单

| 项目 | 目录 | 说明 |
| --- | --- | --- |
| AI 治理总体架构共创包 | [`ai-governance-architecture-kit/`](ai-governance-architecture-kit/) | 通过多轮访谈梳理本单位的 AI 战略、治理机制、应用与资产、数据与模型管理、风险与安全、供应链、全生命周期流程和分阶段建设计划；由同一份架构图填充数据生成 Word 公文式汇报稿、高清架构图、可编辑 SVG、差距矩阵和流程附件。 |

## 目录结构

```text
FinAISec/
├── README.md                     合集总览（本文件）
├── LICENSE                       Apache License 2.0
├── NOTICE                        项目署名
├── CONTRIBUTING.md               贡献指南
├── CODE_OF_CONDUCT.md            行为准则
├── SECURITY.md                   安全问题报告
└── ai-governance-architecture-kit/
    ├── README.md                 项目说明
    ├── 00_开始这里.md            人的入口与可直接复制的提示词
    ├── SKILL.md                  AI Agent 使用的技能说明
    ├── references/               访谈问题、输出物与验收、制度模板、公文交付标准
    ├── assets/                   架构图高清 PNG 与可编辑 SVG
    └── templates/                公文模板与架构图填充数据
```

## 新增项目约定

新项目放在合集根目录下的独立子目录，目录名使用英文小写短横线（如 `ai-security-governance-kit/`），并至少包含：

- `README.md`：项目定位、适用对象、使用方式、许可说明
- `SKILL.md`：给支持文件读取的 AI Agent 使用的技能说明，含 `name`、`description` frontmatter
- `00_开始这里.md`：交给人的入口，含可直接复制的提示词
- `references/`、`assets/`、`templates/`：按项目需要提供

## 使用

1. 选择需要的项目目录，把整个目录交给支持文件读取的 AI Agent。
2. 让 Agent 先读该项目目录下的 `00_开始这里.md`、`SKILL.md`、`references/` 和 `assets/`。
3. 按项目的多轮交互规则推进，不要一次性索要全部答案。
4. 不向 Agent 提供客户信息、账号口令、密钥、真实内网地址、源代码或未脱敏日志。

## 许可证

除文件中另有说明外，本合集所有项目和配套资料以 Apache License 2.0 发布，完整条款见 [LICENSE](LICENSE)，项目署名见 [NOTICE](NOTICE)。

本项目是治理设计辅助材料，不构成法律意见、监管结论或合规认证；正式使用前需由本单位法务、合规、风险和科技部门结合现行制度与监管口径审核。
