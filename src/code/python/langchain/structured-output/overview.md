---
title: 概述
icon: fas:book-open
order: 1
---

在实际工程中，我们往往希望大模型直接返回程序可直接读取的数据结构，而不仅仅是一段自由发挥的文本。本章将由浅入深介绍结构化输出的价值、`with_structured_output()` 支持的四种模式，以及相应的类型校验与获取方式。

## 1.什么是结构化输出

LangChain 的结构化输出（Structured Output）指的是：

> 要求模型最终返回一个符合预定义结构的数据对象，例如固定字段的 JSON、Pydantic 模型或 `TypedDict`，而不再是无格式的自然语言文本。

它的核心目标是把“**自然语言回答**”变成“**程序可以稳定消费的数据**”。

例如，不是让模型输出：

> 盗梦空间在 2010 年上映，导演是克里斯托弗·诺兰，评分 9.3。

而是让它输出成类似这样的结构：

```json
{
    "title": "盗梦空间",
    "year": 2010,
    "director": "克里斯托弗·诺兰",
    "rating": 9.3
}
```

这样做的价值主要有三点：

- **更容易被代码处理**：下游系统可以直接读取字段，而不必再从自然语言里做正则或文本解析。
- **结果更稳定**：减少“模型每次说法不同但意思相近”导致的解析失败。
- **更适合工程化**：适用于表单抽取、分类、路由、工具参数生成、工作流状态传递等场景。

## 2.传统方式 vs 结构化输出

下面两段伪代码对比了传统手动解析与结构化输出的代码复杂度（`model` 与 `Person` 为示意对象）：

### 2.1 传统方式（繁琐、不推荐）

```python
# 1. 提示词要求 JSON
prompt = "以 JSON 格式返回：{name, age, occupation}"
response = model.invoke(prompt)

# 2. 手动解析
import json
data = json.loads(response.content)

# 3. 手动验证类型
if not isinstance(data["age"], int):
    raise ValueError("age must be int")

# 4. 手动创建对象
person = Person(**data)
```

### 2.2 结构化输出（简洁）

```python
# 一步到位
structured_llm = model.with_structured_output(Person)
person = structured_llm.invoke("张三是一名 30 岁的软件工程师")
# ✅ 自动解析、验证并创建对象
```

### 2.3 为什么推荐结构化输出

在没有 Pydantic 等结构化方案之前，开发者需要写大量的 Prompt 反复叮嘱大模型“请只返回 JSON，不要带任何解释”，再自行编写繁琐的 `json.loads()` 和 `try...except` 容错代码。

结合 Pydantic 与 `with_structured_output()` 之后：

- **Prompt 更干净**：字段类型和 `description` 会自动转为 Schema 约束交给模型，不必手写格式说明。
- **类型安全**：IDE 能获得完整类型提示与自动补全，代码运行前即可做静态检查。
- **结果更稳定**：依托大模型厂商底层的工具调用（Function Calling）或原生 JSON Schema 约束能力，显著降低了格式出错率。

## 3.结构化输出模式

目前 LangChain 1.x 中，模型对象可通过 `with_structured_output()` 绑定以下四种**输出模式**（Schema）：

| 输出模式 | 核心特点 | 返回类型 | 是否自动校验 | 适用场景 |
| :---: | :---: | :---: | :---: | :---: |
| **Pydantic** | 支持字段校验、描述与嵌套结构，功能最丰富 | Schema 类实例 | 是（不匹配抛异常） | 绝大多数业务场景（推荐） |
| **TypedDict** | Python 类型注解字典，语法轻量 | 字典（`dict`） | 否 | 仅需类型提示、无需运行时校验 |
| **JSON Schema** | 标准 JSON 对象描述，跨语言通用 | 字典（`dict`） | 否 | 需与前端、配置或接口动态对齐 |
| **dataclass** | Python 标准库数据类，轻量且无需额外依赖 | 字典（`dict`） | 否 | 偏好标准库定义数据结构的场景 |

::: info 所有模型都支持结构化输出吗？
大部分现代大模型均已原生支持（通常基于函数调用或原生 JSON Schema 约束实现）：

- ✅ OpenAI（如 `gpt-4o`、`gpt-4` 等）
- ✅ DeepSeek（如 `deepseek-chat` 等）
- ✅ Anthropic（如 `claude-3` 及后续系列）
- ✅ Groq / Google Gemini 等主流模型
- ❌ 部分较早期的旧模型不支持

对于不支持原生工具调用或结构化输出的模型，LangChain 通常会回退到“提示词约束 + 输出解析器（OutputParser）”的解析方式。
:::
