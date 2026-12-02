---
title: 拓展与最佳实践
icon: fas:circle-plus
order: 4
---

本节介绍如何通过 `tool_choice` 控制模型的工具调用策略，并汇总实际开发中的工具设计最佳实践。

以下示例均基于同一个已初始化好的 `model`：

```python title = "05.tool_choice的使用.ipynb"
from langchain.chat_models import init_chat_model
from dotenv import load_dotenv

import os

load_dotenv(override=True)

DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL")

model = init_chat_model(
    model="deepseek-flash",
    model_provider="deepseek",
    api_key=DEEPSEEK_API_KEY,
    base_url=DEEPSEEK_BASE_URL
)
```

## 1.强制使用工具

### 1.1 tool_choice 参数说明

`bind_tools()` 可以传递参数 `tool_choice`，用于控制模型是否调用工具以及如何选择工具。

该参数最终会映射到请求 `payload` 的 `tool_choice` 字段中，OpenAI 和 DeepSeek 的官方 API 服务对于 `tool_choice` 的取值做了相同的规定：

OpenAI 官方文档：

![OpenAI 官方文档关于 tool_choice 的说明](/assets/image/code/python/langchain/tools/openai-tool-choice-docs.png)

DeepSeek 官方文档：

![DeepSeek 官方文档关于 tool_choice 的说明](/assets/image/code/python/langchain/tools/deepseek-tool-choice-docs.png)

常用取值说明如下：

- `none`：模型不会调用任何工具，而是直接生成文本回复。
- `auto`（**默认值**）：模型可以自主决定不调用工具，或调用一个及多个工具。
- `required`：模型必须调用一个或多个工具。
- `any`：LangChain 支持传入 `"any"`（或布尔值 `True`），底层在 OpenAI 兼容接口中会自动转换为 `"required"`。
- 指定工具名（如 `"get_weather2"`）：LangChain 底层会自动转换为 `{"type": "function", "function": {"name": "get_weather2"}}`，用于要求模型调用特定工具。

### 1.2 none 值举例

```python title = "05.tool_choice的使用.ipynb"
from langchain_core.tools import tool
from rich import print as rprint

@tool(parse_docstring=True)
def get_weather(city: str) -> str:
    """
    获取当日天气

    Args:
        city: 城市名称
    """
    return f'{city}当天晴朗'

model_with_tools = model.bind_tools([get_weather], tool_choice="none")

response = model_with_tools.invoke("北京今天的天气如何？")
rprint(response)
```

运行结果：

```
AIMessage(
    content='我无法获取实时天气数据，因此不能准确告诉你北京今天（2026-05-07）的天气。建议你查看中国天气网、北京市气象局或手机天气App，以获取最新预报和预警信息。',
    additional_kwargs={
        'refusal': None,
        'reasoning_content': '我们需要回答北京今天天气。需要实时信息但无工具？作为模型知识不实时。需要说明无法获取实时天气，建议查看天气预报。但用户问今天。当前日期2026-05-07。不能编造。可以给一般建议，询问具体区域？最好简洁。需要中文。可以提供如何查：中国天气网、天气App。由于没有联网/实时数据。最终要诚实。'
    },
    response_metadata={
        'token_usage': {
            'completion_tokens': 133,
            'prompt_tokens': 35,
            'total_tokens': 168,
            'completion_tokens_details': {
                'accepted_prediction_tokens': None,
                'audio_tokens': None,
                'reasoning_tokens': 85,
                'rejected_prediction_tokens': None
            },
            'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 0},
            'prompt_cache_hit_tokens': 0,
            'prompt_cache_miss_tokens': 35
        },
        'model_provider': 'deepseek',
        'model_name': 'deepseek-flash',
        'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
        'id': '32ef2524-ec10-4915-8060-7bb9549b0a48',
        'finish_reason': 'stop',
        'logprobs': None
    },
    id='lc_run--01a23711-390c-7096-aead-9fc6489fa4d8-0',
    tool_calls=[],
    invalid_tool_calls=[],
    usage_metadata={
        'input_tokens': 35,
        'output_tokens': 133,
        'total_tokens': 168,
        'input_token_details': {'cache_read': 0},
        'output_token_details': {'reasoning': 85}
    }
)
```

### 1.3 auto 值举例

`tool_choice` 的默认值就是 `auto`（需要工具时自动调用，不需要时直接回复）。

```python title = "05.tool_choice的使用.ipynb"
from langchain_core.tools import tool
from rich import print as rprint

@tool(parse_docstring=True)
def get_weather(city: str) -> str:
    """
    获取当日天气

    Args:
        city: 城市名称
    """
    return f'{city}当天晴朗'

model_with_tools = model.bind_tools([get_weather], tool_choice="auto")

response = model_with_tools.invoke("北京今天的天气如何？")
rprint(response)
```

运行结果：

```
AIMessage(
    content='',
    additional_kwargs={
        'refusal': None,
        'reasoning_content': "The user asks about Beijing's weather today. Let me call the tool."
    },
    response_metadata={
        'token_usage': {
            'completion_tokens': 54,
            'prompt_tokens': 298,
            'total_tokens': 352,
            'completion_tokens_details': {
                'accepted_prediction_tokens': None,
                'audio_tokens': None,
                'reasoning_tokens': 15,
                'rejected_prediction_tokens': None
            },
            'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 128},
            'prompt_cache_hit_tokens': 128,
            'prompt_cache_miss_tokens': 170
        },
        'model_provider': 'deepseek',
        'model_name': 'deepseek-flash',
        'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
        'id': '40d9f53c-2e32-4a16-b003-70d824133de2',
        'finish_reason': 'tool_calls',
        'logprobs': None
    },
    id='lc_run--01a23713-dd94-74cf-bf6b-1c5f18a300a1-0',
    tool_calls=[
        {
            'name': 'get_weather',
            'args': {'city': '北京'},
            'id': 'call_00_AiHiUAsZvCQauQtev3cK0058',
            'type': 'tool_call'
        }
    ],
    invalid_tool_calls=[],
    usage_metadata={
        'input_tokens': 298,
        'output_tokens': 54,
        'total_tokens': 352,
        'input_token_details': {'cache_read': 128},
        'output_token_details': {'reasoning': 15}
    }
)
```

### 1.4 required 值举例

```python title = "05.tool_choice的使用.ipynb"
from langchain_core.tools import tool
from rich import print as rprint

@tool(parse_docstring=True)
def get_weather(city: str) -> str:
    """
    获取当日天气

    Args:
        city: 城市名称
    """
    return f'{city}当天晴朗'

model_with_tools = model.bind_tools([get_weather], tool_choice="required")

response = model_with_tools.invoke("1 + 1 = ？")
rprint(response)
```

按接口规范，`tool_choice="required"` 要求模型必须调用至少一个工具（例如在 OpenAI 系列模型中，即便提问 `"1 + 1 = ？"` 也会强制触发 `get_weather`）；但在 `deepseek-flash` 实测中，模型在思考后判断无需工具，依然直接给出了文本回复（`tool_calls=[]`）。

运行结果：

```
AIMessage(
    content='1 + 1 = 2',
    additional_kwargs={
        'refusal': None,
        'reasoning_content': 'The user asks a simple math question. No tool needed.'
    },
    response_metadata={
        'token_usage': {
            'completion_tokens': 20,
            'prompt_tokens': 300,
            'total_tokens': 320,
            'completion_tokens_details': {
                'accepted_prediction_tokens': None,
                'audio_tokens': None,
                'reasoning_tokens': 12,
                'rejected_prediction_tokens': None
            },
            'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 128},
            'prompt_cache_hit_tokens': 128,
            'prompt_cache_miss_tokens': 172
        },
        'model_provider': 'deepseek',
        'model_name': 'deepseek-flash',
        'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
        'id': '98fa13f9-ec0d-4ae0-9e58-e90c16cb3e19',
        'finish_reason': 'stop',
        'logprobs': None
    },
    id='lc_run--01a23717-3add-7349-8563-3971bd858432-0',
    tool_calls=[],
    invalid_tool_calls=[],
    usage_metadata={
        'input_tokens': 300,
        'output_tokens': 20,
        'total_tokens': 320,
        'input_token_details': {'cache_read': 128},
        'output_token_details': {'reasoning': 12}
    }
)
```

::: warning 注意
`tool_choice` 的强制约束力度取决于底层模型与推理模式的实际支持情况：不同供应商、甚至同一供应商在开启思考模式时，对 `required` 或指定工具名的约束严格程度并不完全一致（当用户输入与工具毫无关联时，部分模型仍可能跳过工具直接回答）。因此，生产代码中不能只依赖 `tool_choice` 兜底，仍需校验 `response.tool_calls` 是否为空。
:::

### 1.5 强制调用特定的工具

当绑定了多个功能相近的工具时，可以将 `tool_choice` 设为具体的工具名称，引导模型调用指定的工具（在 `deepseek-flash` 下同样仅在问题与工具语义相关时稳定生效）。

```python title = "05.tool_choice的使用.ipynb"
from langchain_core.tools import tool
from rich import print as rprint

@tool(parse_docstring=True)
def get_weather1(city: str) -> str:
    """
    获取当日天气

    Args:
        city: 城市名称
    """
    return f'{city}当天晴朗'

@tool(parse_docstring=True)
def get_weather2(city: str) -> str:
    """
    获取当日天气

    Args:
        city: 城市名称
    """
    return f'{city}当天晴朗'

model_with_tools = model.bind_tools([get_weather1, get_weather2], tool_choice="get_weather2")

response = model_with_tools.invoke("北京今天的天气如何？")
rprint(response)
```

运行结果：

```
AIMessage(
    content='',
    additional_kwargs={'refusal': None, 'reasoning_content': ''},
    response_metadata={
        'token_usage': {
            'completion_tokens': 40,
            'prompt_tokens': 299,
            'total_tokens': 339,
            'completion_tokens_details': {
                'accepted_prediction_tokens': None,
                'audio_tokens': None,
                'reasoning_tokens': 0,
                'rejected_prediction_tokens': None
            },
            'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 128},
            'prompt_cache_hit_tokens': 128,
            'prompt_cache_miss_tokens': 171
        },
        'model_provider': 'deepseek',
        'model_name': 'deepseek-flash',
        'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
        'id': '3da55fc9-b64b-4984-850d-3435e1dcf741',
        'finish_reason': 'tool_calls',
        'logprobs': None
    },
    id='lc_run--01a2371a-5d5a-754e-aee4-e868adc24ac4-0',
    tool_calls=[
        {
            'name': 'get_weather2',
            'args': {'city': '北京'},
            'id': 'call_00_ET_VICE1jyKJVJtuD1eeF6Q6064',
            'type': 'tool_call'
        }
    ],
    invalid_tool_calls=[],
    usage_metadata={
        'input_tokens': 299,
        'output_tokens': 40,
        'total_tokens': 339,
        'input_token_details': {'cache_read': 128},
        'output_token_details': {'reasoning': 0}
    }
)
```

## 2.工具开发最佳实践

### 2.1 保持描述清晰

大模型完全依赖工具名、`docstring` 与参数约束来判断是否调用工具及如何传参。建议配合 `@tool(parse_docstring=True)` 写清楚每个参数的示例与格式要求：

```python
from langchain_core.tools import tool

# ✅ 好：参数格式、示例与返回说明清晰
@tool(parse_docstring=True)
def search_flights(origin: str, destination: str, date: str) -> str:
    """
    搜索航班信息

    Args:
        origin: 出发城市，如"北京"
        destination: 目的地城市，如"上海"
        date: 出发日期，格式 YYYY-MM-DD

    Returns:
        可用航班的 JSON 字符串列表
    """
    ...
```

### 2.2 坚持单一职责

尽量让每个工具只负责一件事。把多个不相关功能塞进同一个工具里，会增加模型传错参数的概率：

```python
from langchain_core.tools import tool

# ❌ 不好：一个工具做太多事
@tool
def do_everything(action: str, data: str) -> str:
    """做各种事情"""
    if action == "weather":
        ...
    elif action == "calculate":
        ...
    elif action == "search":
        ...

# ✅ 好：每个工具职责单一
@tool
def get_weather(city: str) -> str:
    """获取天气"""
    ...

@tool
def calculator(operation: str, a: float, b: float) -> str:
    """计算"""
    ...
```

### 2.3 工具失败的三层防护

外部接口与工具执行难免出错，工程实践中通常按“工具内部 → Agent 引导 → 调用重试”三层来处理异常：

#### 2.3.1 第 1 层：工具内部捕获异常

在工具函数内部捕获可预见的异常并**返回清晰的错误提示文本**（而不是直接让异常中断流程），让大模型看到错误原因后自行调整参数或换用其他方法：

```python
from langchain_core.tools import tool

@tool(parse_docstring=True)
def divide(a: float, b: float) -> str:
    """
    除法计算

    Args:
        a: 被除数
        b: 除数
    """
    try:
        if b == 0:
            return "错误：除数不能为零"
        result = a / b
        return f"{a} / {b} = {result}"
    except Exception as e:
        return f"计算错误：{e}"
```

#### 2.3.2 第 2 层：Agent 级提示引导

在使用 `create_agent()` 构建智能体时，可通过 `system_prompt` 明确告知模型遇到工具失败时的应对策略：

```python
from langchain.agents import create_agent

agent = create_agent(
    model=model,
    tools=[...],
    system_prompt="如果工具调用失败，请根据错误信息调整参数或尝试使用其他方法解决问题。"
)
```

#### 2.3.3 第 3 层：调用级重试

在涉及网络请求或外部 API 时，临时抖动很常见，可借助 `tenacity` 的 `@retry` 装饰器为整体调用加上**容错重试**机制：

```python
from tenacity import retry, stop_after_attempt

# 配置重试规则：如果失败，最多尝试 3 次（第 1 次正常调用 + 2 次重试）
@retry(stop=stop_after_attempt(3))
def call_agent(question: str):
    return agent.invoke({"messages": [{"role": "user", "content": question}]})
```

执行流程如下：

1. 调用 `call_agent("你好")`；
2. 进入函数，执行 `agent.invoke(...)`；
3. 如果执行成功：正常返回结果，`@retry` 不做额外处理；
4. 如果执行报错：`@retry` 拦截异常并自动重新触发 `agent.invoke(...)`；
5. 如果连续 3 次均失败：不再重试，将最后一次的异常正式抛出。

### 2.4 优先返回字符串

在传统 Python 代码中返回 `dict` 方便后续处理，但在 LangChain 工具中，**强烈建议返回 `str`**（结构化数据可用 JSON 字符串表示）：

```python
import json
from langchain_core.tools import tool

# ✅ 好：返回 JSON 字符串
@tool
def get_user_info(user_id: str) -> str:
    """获取用户信息"""
    user = {"id": user_id, "name": "张三"}
    return json.dumps(user, ensure_ascii=False)

# ❌ 不好：直接返回字典（部分场景存在格式与转义问题）
@tool
def get_user_info_bad(user_id: str) -> dict:
    """获取用户信息"""
    return {"id": user_id, "name": "张三"}
```

这样做的两个主要原因：

1. **大语言模型本质只处理文本**：工具返回值最终需要写入 `ToolMessage.content` 交给模型阅读；
2. **避免中文被转义导致理解受干扰**：如果直接返回包含中文的字典 `{"name": "张三"}`，框架在默认序列化时可能将其转为 Unicode 转义序列 `{"name": "\u5f20\u4e09"}`。模型直接阅读中文 `张三` 往往比阅读转义字符更稳定、准确。

::: info 说明
`json.dumps()` 是 Python 标准库 `json` 模块中的函数，用于将字典、列表等 Python 对象序列化为 JSON 格式字符串。其中 `ensure_ascii` 参数默认为 `True`，会把非 ASCII 字符（如中文）转为 `\uXXXX` 转义序列；将其设为 `False` 后，中文和表情符号就能以可读文本形式直接保留在 JSON 字符串中。
:::

### 2.5 选择同步与异步工具

根据任务类型选择同步或异步定义方式，可以更好发挥运行时并发能力：

- **同步工具**：逻辑简单、无阻塞或偏 CPU 密集型的计算任务；
- **异步工具**：涉及网络 API 请求、数据库查询、文件读写等 IO 密集型任务。

```python
from langchain_core.tools import tool

# 同步工具
@tool
def sync_tool(x: str) -> str:
    """同步处理工具"""
    return process(x)

# 异步工具
@tool
async def async_tool(x: str) -> str:
    """异步处理工具"""
    return await async_process(x)
```
