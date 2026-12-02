---
title: 概述
icon: fas:book-open
order: 1
---

## 1.工具的重要性

要构建更强大的 AI 工程应用，只有生成文本这样的“**纸上谈兵**”能力自然是不够的。

工具是赋予大语言模型**与外部世界交互能力**的关键组件，从而能让智能体执行搜索、计算、数据库查询、邮件发送或调用第三方 API 等，进而构建功能强大的 AI 应用。借助工具，大模型才能从“**认识世界**”走向“**改变世界**”。

按应用场景划分，工具大致覆盖这几类能力：

![LangChain 工具的应用场景：搜索、计算、数据库与文件、邮件沟通](/assets/image/code/python/langchain/tools/langchain-tool-categories.webp)

工具也是构建智能体的核心要素之一——它和记忆、规划决策、行动一起构成智能体架构：

![智能体架构中的工具（Tools）](/assets/image/code/python/langchain/tools/agent-architecture-diagram.webp)

本章由浅入深展开：先看两种调用方式，再看整体流程，最后从消息流转的角度把工具调用拆开看。

## 2.工具调用的方式

在 LangChain 中，工具（Tools）实际上是指明确定义了输入和输出的**可调用函数**。因此，**工具调用（Tool Calling）**也被称为**函数调用（Function Calling）**。

具体有两种调用方式：

### 2.1 直接调用

适合测试时使用：直接调用工具本身，不经过模型。

```python title = "01.Tool使用的概述.ipynb"
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """
    获取指定城市的天气信息

    参数:
        city: 城市名称，如"北京"、"上海"

    返回:
        天气信息字符串
    """
    # 你的实现
    return city + "晴天，温度 15°C"

print(get_weather.invoke({"city": "深圳"}))
```

运行结果：

```
深圳晴天，温度 15°C
```

### 2.2 绑定到模型（主流）

开发中主要用这种方式：把工具交给模型，由模型决定何时调用、传什么参数。

```python title = "01.Tool使用的概述.ipynb"
from langchain.chat_models import init_chat_model
from langchain_core.tools import tool
from dotenv import load_dotenv

import os

load_dotenv(override=True)

DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL")

# 初始化模型
model = init_chat_model(
    model="deepseek-flash",
    model_provider="deepseek",
    api_key=DEEPSEEK_API_KEY,
    base_url=DEEPSEEK_BASE_URL,
)

@tool
def get_weather(city: str) -> str:
    """
    获取指定城市的天气信息
    """
    # 你的实现
    return city + "晴天，温度 15°C"

model_with_tools = model.bind_tools([get_weather])

response = model_with_tools.invoke("北京天气如何？")
# 换成与天气无关的问题，模型会直接回答、不产生 tool_calls
# response = model_with_tools.invoke("2 + 3 = ？")

if response.tool_calls:
    print("AI 想调用工具：", response.tool_calls)
else:
    print("AI 直接回答：", response.content)
```

运行结果：

```
AI 想调用工具： [{'name': 'get_weather', 'args': {'city': '北京'}, 'id': 'call_00_dJFjyqo9F0W6AX2M8YLL0182', 'type': 'tool_call'}]
```

## 3.工具调用的整体流程

大模型能根据对话上下文决定何时调用工具以及传递哪些参数。一次完整的工具调用包括四个环节：

1. **绑定工具**：调用模型之前，先把工具的声明（名称、参数、用途说明）交给模型。
2. **模型决策**：模型判断是否需要调用工具；需要就返回带 `tool_calls` 的 `AIMessage`（含工具名与参数），不需要就直接回复。
3. **执行工具**：真正执行函数的是开发者（或 Agent 运行时），不是模型本身。
4. **回传结果**：把工具返回值包成 `ToolMessage` 追加到消息列表，再次调用模型，由模型生成最终答复。

上面四个环节的时序关系如下（图中“AI 助手或应用”就是我们要编写的那部分）：

![工具调用的整体时序流程](/assets/image/code/python/langchain/tools/tool-call-sequence-flow.webp)

在整个链路中，我们现在编写的 LangChain 应用扮演的是**AI 助手或应用**这一侧——负责准备工具、执行工具、维护消息列表；模型只负责“调哪个工具、传什么参数”这个决策。

消息层面具体怎么流转，见第 4 节。

## 4.从 Message 流转看工具的调用

下面两小节都基于同一个已经初始化好的 `model`：

```python title = "01.Tool使用的概述.ipynb"
from langchain.chat_models import init_chat_model
from dotenv import load_dotenv

import os

load_dotenv(override=True)

DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL")

# 初始化模型
model = init_chat_model(
    model="deepseek-flash",
    model_provider="deepseek",
    api_key=DEEPSEEK_API_KEY,
    base_url=DEEPSEEK_BASE_URL,
)
```

### 4.1 方式 1：不使用 @tool 修饰

```python title = "01.Tool使用的概述.ipynb"
from langchain.messages import HumanMessage, ToolMessage

def get_weather(city: str):
    """获取天气的工具"""
    return f"{city}天气晴朗"

# 将模型和工具绑定
model_with_tools = model.bind_tools([get_weather])

messages = [
    HumanMessage("今天北京天气如何")
]

# 模型生成调用工具请求
response = model_with_tools.invoke(messages)

# 添加 AIMessage
messages.append(response)

tool_calls = response.tool_calls

for tool_call in tool_calls:
    if tool_call["name"] == "get_weather":
        # 拼接出 ToolMessage 实例
        tool_response = ToolMessage(
            content=get_weather(**tool_call["args"]),
            tool_call_id=tool_call["id"],
            name=tool_call["name"]
        )
        messages.append(tool_response)

print("=====================> messages <=====================")
for msg in messages:
    msg.pretty_print()
print("=====================> messages <=====================")
final_response = model_with_tools.invoke(messages)
print(f"final_response: \n{final_response}")
```

运行结果：

```
=====================> messages <=====================
================================ Human Message =================================

今天北京天气如何
================================== Ai Message ==================================
Tool Calls:
  get_weather (call_00_kgJ94Lxd6aFo4AfOuKl97974)
 Call ID: call_00_kgJ94Lxd6aFo4AfOuKl97974
  Args:
    city: 北京
================================= Tool Message =================================
Name: get_weather

北京天气晴朗
=====================> messages <=====================
final_response:
content='今天北京天气晴朗 ☀️\n\n不过这个工具只返回了天气状况，没有给出具体温度和风力等信息……（后略）'
```

可以看到：`ToolMessage` 里的 `content` 和 `tool_call_id` 都是我们自己填的，`name` 也要手动对齐——这正是 4.2 用 `@tool` 想省掉的活。

### 4.2 方式 2：使用 @tool 修饰

```python title = "01.Tool使用的概述.ipynb"
from langchain.messages import HumanMessage, ToolMessage
from langchain_core.tools import tool
from rich import print as rprint

@tool
def get_weather(city: str):
    """获取天气的工具"""
    return f"{city}天气晴朗~"

# 将模型和工具绑定
model_with_tools = model.bind_tools([get_weather])

# 声明一个消息列表
messages = [
    HumanMessage("今天北京天气如何")
]

# 模型生成调用工具请求
response = model_with_tools.invoke(messages)

# 添加 AIMessage 到消息列表中
messages.append(response)

# rprint(response)

tool_calls = response.tool_calls

for tool_call in tool_calls:
    if tool_call["name"] == "get_weather":
        # 模型只负责发起调用，真正的执行由我们来做：
        # @tool 修饰过的函数可以直接 invoke(tool_call)，返回 ToolMessage
        tool_response = get_weather.invoke(tool_call)
        print(type(tool_response))  # 确认返回类型是 ToolMessage
        messages.append(tool_response)

print("=====================> messages <=====================")
for msg in messages:
    msg.pretty_print()
print("=====================> messages <=====================")
final_response = model_with_tools.invoke(messages)
print(f"final_response: \n{final_response}")
```

:::info 说明
被 `@tool` 修饰的函数可以通过 `invoke()` 直接接收 `tool_call` 字典（包含工具名、参数及 `id` 等信息）并执行函数，自动返回 `ToolMessage` 实例，无需再手动拼接 `ToolMessage`。
:::

运行结果：

```
<class 'langchain_core.messages.tool.ToolMessage'>
=====================> messages <=====================
================================ Human Message =================================

今天北京天气如何
================================== Ai Message ==================================
Tool Calls:
  get_weather (call_00_xdaQ9Dy6yUHvRE1km1uu1234)
 Call ID: call_00_xdaQ9Dy6yUHvRE1km1uu1234
  Args:
    city: 北京
================================= Tool Message =================================
Name: get_weather

北京天气晴朗~
=====================> messages <=====================
final_response:
content='今天北京天气晴朗 ☀️，适合外出活动，不过记得注意防晒和补水～'
additional_kwargs={
    'refusal': None,
    'reasoning_content': ''
}
response_metadata={
    'token_usage': {
        'completion_tokens': 20,
        'prompt_tokens': 360,
        'total_tokens': 380,
        'completion_tokens_details': {
            'accepted_prediction_tokens': None,
            'audio_tokens': None,
            'reasoning_tokens': 0,
            'rejected_prediction_tokens': None
        },
        'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 128},
        'prompt_cache_hit_tokens': 128,
        'prompt_cache_miss_tokens': 232
    },
    'model_provider': 'deepseek',
    'model_name': 'deepseek-flash',
    'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
    'id': '1b2800fe-5b34-4d6f-92fc-6e6a4e7f4d76',
    'finish_reason': 'stop',
    'logprobs': None
}
id='lc_run--01a208b3-37fa-7114-8713-49f746786c1f-0'
tool_calls=[]
invalid_tool_calls=[]
usage_metadata={
    'input_tokens': 360,
    'output_tokens': 20,
    'total_tokens': 380,
    'input_token_details': {'cache_read': 128},
    'output_token_details': {'reasoning': 0}
}
```

以上面 4.1 的手动拼接流程为例，消息在各方之间是这样流转的：

![工具调用过程中的消息流转](/assets/image/code/python/langchain/tools/tool-call-message-flow.webp)

**工具调用流程总结：**

如果希望大模型根据工具的执行结果来回答，完整流程包括四个步骤：

1. **模型绑定工具**：通过 `model.bind_tools([...])` 绑定一个或多个工具。
2. **模型生成工具调用请求**：用户提问后调用模型（如 `invoke()`）；如果需要调用工具，模型返回包含工具调用信息（工具名称和参数）的 `AIMessage`。
3. **开发者手动执行工具**：从响应中提取工具调用信息，手动执行对应的工具（如 `工具.invoke()`）。
4. **将 `ToolMessage` 传给模型生成最终结果**：把用户提问、`AIMessage` 和工具执行结果 `ToolMessage` 一起交给模型，模型生成最终回复。

:::warning 注意
大模型调用工具是单次推理，直接响应，**需要开发者手动执行工具**并管理循环，适合简单、确定的任务。
:::
