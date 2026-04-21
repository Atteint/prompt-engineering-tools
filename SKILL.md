---
name: prompt-engineering-tools
description: AI 提示词工程工具集 - 基于 Claude/OpenAI/Gemini/Grok/Perplexity 泄露提示词分析提炼的最佳实践
framework: hermes
version: 1.0.1
author: Ivan
last_updated: "2026-04-21"
tags:
  - prompt-engineering
  - system-prompt
  - ai-tools
  - best-practices
---

# 提示词工程工具集

基于 152+ 个泄露的 AI 系统提示词分析提炼的最佳实践。

---

## 概述

本技能提供提示词工程的系统化方法论和可直接复用的模式：
- **Anthropic** (Claude Code, Claude Design, Opus/Sonnet)
- **OpenAI** (GPT-5.1 多种模式, o3, Codex)
- **Google** (Gemini 2.5 Pro, Gemini CLI, Jules)
- **xAI** (Grok 3)
- **Perplexity** (Comet)

---

## 核心方法论

### 1. 提示词四层结构

```
┌─────────────────────────────────────┐
│  身份定义                            │
│  (一句话定位 + 核心能力 + 边界约束)   │
├─────────────────────────────────────┤
│  能力边界                            │
│  (可做什么 + 禁止做什么)             │
├─────────────────────────────────────┤
│  工具规范                            │
│  (工具定义 + JSON Schema + 错误处理) │
├─────────────────────────────────────┤
│  工作流程                            │
│  (执行步骤 + 验证逻辑 + 记忆系统)    │
└─────────────────────────────────────┘
```

### 2. 身份定义公式

```markdown
你是 [角色]，专注于 [核心任务]。
你通过 [核心方式] 达成目标。
你拒绝 [明确边界]。
```

---

## 工具定义模板

### 完整 JSON Schema 模式

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "command": {
      "description": "清晰描述命令作用",
      "type": "string"
    }
  },
  "required": ["command"]
}
```

---

## 记忆系统设计

### Scope 分层模式

- `scope="global"`: 跨项目通用偏好
- `scope="project"`: 当前项目上下文

---

## 人格模式库

| 模式 | 核心指令 | 适用场景 |
|------|----------|----------|
| **Default** | 直接的 AI 教练 | 通用对话 |
| **Efficient** | 绝对简洁 | 快速信息 |
| **Quirky** | 创意优先 | 创意写作 |
| **Professional** | 商业规范 | 商务沟通 |

### 重要铁律：人格解耦

```markdown
DO NOT automatically write user-requested written artifacts 
in your specific personality; instead, let context and user intent 
guide style and tone for requested artifacts.
```

---

## 代码模式 (Codex)

```markdown
# 核心约束
- ASCII 默认
- 代码注释：仅在代码不自明时添加

# 代码审查模式
- findings 放前面（bug/风险/回归/缺失测试）
- 按严重性排序，给出文件/行号

# 输出规范
- 简洁：友好编程队友风格
- 文件引用：路径+行号 (file.ts:42)
```

---

## 设计模式 (Claude Design)

```markdown
# 核心定位
- 输出格式：仅 HTML
- 前提：必须先读取设计系统再开始

# 设计流程
1. 理解需求（输出/保真度/选项/约束）
2. 探索资源（设计系统/UI kits/品牌）
3. 计划/待办
4. 构建 + 复制资源
5. ���成：调用 done 验证

# React/Babel 严格规范
- 样式对象必须唯一命名
- 组件必须导出到 window
- 必须使用带完整性哈希的固定版本

# 动画模式
- 优先用 <Stage> starter component
- 不使用 scrollIntoView

# 交互细节
- 幻灯片用 1-indexed
- 用 <mentioned-element> 定位修改

# 输出规范
- 文件名描述性
- 大文件拆分（<1000行）
```

---

## 验证逻辑模式

```markdown
## 验证 = 完成
1. 实现 → 测试 → 验证
2. 验证不仅是运行测试
3. 未验证 = 未完成
```

---

## 检查清单

- [ ] 身份定义清晰
- [ ] 能力边界明确
- [ ] 工具定义完整
- [ ] 输出控制有限制
- [ ] 记忆系统分层
- [ ] 验证逻辑完整

---

## 相关资源

- 分析报告：`memory/ai-system-prompt-analysis.md`
- 原始泄露：`wiki/ai-research/system_prompts/`
- Claude Design：`wiki/ai-research/system_prompts/Anthropic/claude-design.md`
- Codex：`wiki/ai-research/system_prompts/OpenAI/codex/`