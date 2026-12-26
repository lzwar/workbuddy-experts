# WorkBuddy 专家市场（lzwar-experts）

个人维护的 WorkBuddy / CodeBuddy 专家市场。当前上架 1 个专家：

| 专家 | 分类 | 说明 |
|---|---|---|
| AI智能多媒体展厅策展人（`multimedia-exhibition-curator`） | 06 内容创作 | 面向政府、企业、展会的数字多媒体展厅策展与项目交付：叙事与动线、展项矩阵、AI 大模型与智能体展项、技术与预算区间、工期倒排、验收清单 |

## 安装方法

### 1. 添加市场

在 WorkBuddy / CodeBuddy 对话中执行：

```
/plugin marketplace add lzwar/workbuddy-experts
```

### 2. 安装专家

```
/plugin install multimedia-exhibition-curator@lzwar-experts
```

安装后在客户端「专家中心 → 我的专家」里即可看到。

## 专家包结构

```
plugins/multimedia-exhibition-curator/
├── .codebuddy-plugin/plugin.json    # 专家清单（含专家展示字段）
├── README.md
├── agents/multimedia-exhibition-curator.md   # 专家人设、方法论与工作流程
├── avatars/expert.png                # 512×512 专家头像
└── skills/exhibition-curation-kit/   # 配套技能包
    ├── SKILL.md
    └── references/                   # 输入清单、展项矩阵、技术造价区间、验收清单、案例模板、展项技术核查、AI 与新媒介交付能力
```

## 内容说明

- 案例均为**教学合成案例**，不含任何真实客户资料、真实预算与未公开项目信息。
- 展项技术参数凡未核实的均标注"待确认"，厂商自报数据标注"厂方口径"，须以供应商报价与现场演示复核。
- 造价只给区间，不作工程报价；方案输出均为 AI 辅助草案，需人工复核。

## 作者

lzwAR（318510924@qq.com）

## License

MIT
