# Creator 流程

用户脑中有想法，需要结构化成 Skill。

## 核心原则

1. **精简** — 只写 Claude 不知道的信息
2. **自由度匹配** — 高自由度用文字指导，低自由度用脚本
3. **渐进加载** — metadata 总加载，body 触发时加载，references 按需加载

## 创建步骤

### 1. 明确使用场景

问用户：
- 这个 Skill 解决什么问题？
- 什么时候/什么情况会用到？
- 预期输出是什么？

### 2. 确定 Skill 类型

| 类型 | 特征 | 示例 |
|------|------|------|
| **How-to** | 步骤序列 | 部署流程、配置指南 |
| **Decision** | 选择判断 | 选框架、选方案 |
| **Checklist** | 检查验证 | Code Review、上线检查 |
| **Framework** | 思维模型 | SWOT、5W1H |

### 3. 编写 SKILL.md

```yaml
---
name: my-skill
description: |
  一句话说明功能和触发场景。
  触发词："xxx"、"xxx"
---
```

正文结构：

```markdown
# Skill Name

## 适用场景
[什么时候用]

## 步骤
1. [步骤1] - [预期输出]
2. [步骤2] - [预期输出]

## 质量检查
- [ ] 检查项1
- [ ] 检查项2

## 常见错误
- [错误1]: [如何避免]
```

### 4. 验证

- [ ] description 含触发条件
- [ ] 步骤具体可执行
- [ ] < 500 行

## 存放位置

- 项目级：`.claude/skills/[skill-name]/SKILL.md`
- 用户级：`~/.claude/skills/[skill-name]/SKILL.md`
