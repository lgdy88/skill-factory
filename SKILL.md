---
name: skill-factory
description: |
  Skill 创建工厂，统一入口，根据意图自动路由。
  触发词："帮我创建Skill"、"做个技能"、"提取经验"、"总结经验"
---

# Skill Factory

统一的 Skill 创建入口，根据用户意图自动路由到对应流程。

## 智能路由

| 用户意图关键词 | 路由 | 详细流程 |
|---------------|------|----------|
| GitHub、开源、参考项目 | **github** | `references/github.md` |
| 专家、大师、方法论 | **masters** | `references/masters.md` |
| 文档、PDF、文章、URL | **notebook** | `references/notebook.md` |
| 提取经验、刚才学到的 | **extraction** | `references/extraction.md` |
| 其他（默认） | **creator** | `references/creator.md` |

## 执行流程

### Step 1: 判断意图

如果用户意图明确，直接路由：
- "从 GitHub 找个参考做 Skill" → 读取 `references/github.md`
- "参考专家方法" → 读取 `references/masters.md`
- "把这个 PDF 变成 Skill" → 读取 `references/notebook.md`
- "提取一下刚才的经验" → 读取 `references/extraction.md`

如果意图不明确，询问用户：

```
你想怎么创建这个 Skill？

1. 💡 我脑子里有想法（直接结构化）
2. 📦 参考 GitHub 开源项目
3. 🎓 参考专家/大师方法论
4. 📚 从文档/文章提取
5. 🔄 提取刚才的工作经验
```

### Step 2: 读取对应流程

根据选择，读取 `references/` 下的对应文件，按其中的步骤执行。

### Step 3: 最终输出

所有路径最终都生成符合规范的 Skill：

```
skill-name/
├── SKILL.md           # 必需
├── references/        # 可选：详细参考文档
└── scripts/           # 可选：脚本
```

## Skill 规范速查

### YAML 前置信息

```yaml
---
name: my-skill              # kebab-case
description: |
  简洁描述功能和触发场景。
  必须包含"何时使用"。
model: opus                 # 非技术类 Skill 必须用 opus
---
```

### 正文结构

根据 Skill 类型选择：

| 类型 | 结构 |
|------|------|
| **How-to** | 步骤 → 验证 → 常见错误 |
| **Decision** | 选项 → 对比 → 推荐 |
| **Checklist** | 检查项 → 优先级 → 易漏项 |
| **Framework** | 核心概念 → 应用方法 → 局限性 |

## 质量检查

创建完成前验证：

- [ ] description 包含触发条件
- [ ] 步骤具体可执行
- [ ] 无敏感信息
- [ ] 非技术类加了 `model: opus`
