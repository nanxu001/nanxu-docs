---
title: 概述与基础调用
icon: fas:book-open
order: 1
---

## 1.理解 Agents

通用人工智能（AGI）将是 **AI 的终极形态**，几乎已成为业界共识。同样，构建智能体（Agent）则是 AI 工程应用**当下的“终极形态”**，也就是说，Agent 是大模型应用开发的核心。

![通往 AGI 之路与构建智能体](/assets/image/code/python/langchain/agents/agi-to-agent-pathway.png)

### 1.1 什么是 Agent

在大模型应用开发中，智能体（Agent）通常指一种以**大语言模型为推理与决策核心**，结合**记忆**、**工具调用**与环境交互能力，能够进行**规划决策**并执行**复杂任务**以达成目标的软件系统。

**Agent 的关键能力**包括：

- 理解用户问题；
- 学会如何**拆解任务**；
- 判断当前步骤**是否需要工具**；
- 决定具体**调用哪些工具**；
- 结合**工具结果**生成最终回答并持续推进任务。

### 1.2 Agent 的核心组件

在当前的 AI 工程实践中，Agent 的典型核心架构如下图所示：

![AI Agent 的核心架构组件](/assets/image/code/python/langchain/agents/agent-core-components.png)

实际开发中，图中的各个要素并不需要每次都同时出现，可以用一句话概括它们的定位：

- **必须的**：行动（Action）
- **几乎总是存在的**：工具（Tools）
- **有条件存在的**：规划决策（Planning）
- **最容易被省略的**：记忆（Memory）

### 1.3 Agent 的创建与调用

#### 1.3.1 v0.x 时期的创建方式

在 LangChain 0.x 时代，框架内的 Agent 系统经历了“碎片化”阶段。当时的设计理念是**针对不同场景设计特定 Agent**：

- 需要实现思维链推理（ReAct）时，使用 `create_react_agent`；
- 需要结构化输出时，使用 `create_structured_chat_agent`；
- 需要工具调用时，使用 `create_tool_calling_agent`。

以下为 v0.x 历史写法的复杂方式对比示意（`tools` 为工具占位符，不可直接运行）：

```python
# v0.x 需要多个步骤手动组装
from langchain_openai import ChatOpenAI
from langchain.agents import AgentExecutor, create_react_agent
from langchain_core.prompts import PromptTemplate

# 1. 模型初始化
model = ChatOpenAI(model="gpt-4o-mini")

# 2. 创建提示词模板
prompt = PromptTemplate.from_template("""
You are a helpful assistant.

Tools: {tools}
Tool Names: {tool_names}

{agent_scratchpad}
""")

# 3. 创建 Agent
agent = create_react_agent(
    llm=model,
    tools=tools,
    prompt=prompt
)

# 4. 创建执行器
executor = AgentExecutor(
    agent=agent,
    tools=tools,
    verbose=True
)

# 5. 调用
result = executor.invoke({"input": "问题"})
```

这种方式虽然灵活，但也带来了三个明显问题：

1. **心智负担高**：每种 Agent 都要单独记忆不同的 API 与参数；
2. **可组合性差**：多个 Agent 之间难以统一调度与编排；
3. **生态碎片化**：不同模块难以复用或协同演化。

#### 1.3.2 v1.x 的统一入口 create_agent()

LangChain 在 1.0 版本后做出了彻底重构，将所有 Agent 的创建方式**统一为一个入口：`create_agent()`**。它取代了旧版本中的 `create_react_agent`、`create_json_agent`、`create_tool_calling_agent` 等多种分支函数，让开发者用一次调用即可构建不同类型的智能体。

同时，新版底层基于 `LangGraph` 编译为 `CompiledStateGraph`，配合**中间件机制（Middleware）**和**标准模型接口（`invoke` / `stream`）**实现全局统一，让框架更轻量、更稳定，也更容易集成到复杂的工作流与多智能体平台中。

以下为 v1.x 的简洁写法示意（`tool1`、`tool2` 为工具占位符，完整可运行示例见下文）：

```python
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from dotenv import load_dotenv
import os

load_dotenv(override=True)

# 1. 初始化模型
model = init_chat_model(
    model="deepseek-flash",
    model_provider="deepseek",
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url=os.getenv("DEEPSEEK_BASE_URL")
)

# 2. 创建 Agent（一步完成）
agent = create_agent(
    model=model,
    tools=[tool1, tool2],
    system_prompt="Agent 的行为指令"  # 可选
)

# 3. 调用
result = agent.invoke({
    "messages": [{"role": "user", "content": "问题"}]
})
```

## 2.模型的传入方式

在 LangChain 1.2 中，`create_agent()` 是构建智能体的核心入口，底层基于 `LangGraph` 实现。

**`create_agent()` 常用核心参数：**

```python
def create_agent(
    model: str | BaseChatModel,                                               # 必需：聊天模型（字符串标识或模型实例）
    tools: Sequence[BaseTool | Callable[..., Any] | dict[str, Any]] | None = None,  # 可选：工具列表
    *,
    system_prompt: str | SystemMessage | None = None,                         # 系统提示词
    middleware: Sequence[AgentMiddleware[StateT_co, ContextT]] = (),          # 中间件
    response_format: ResponseFormat[ResponseT] | type[ResponseT] | dict[str, Any] | None = None,  # 结构化输出策略 / Schema
    checkpointer: Checkpointer | None = None,                                 # 状态检查点（单线程记忆持久化）
    store: BaseStore | None = None,                                           # 跨线程持久存储
    interrupt_before: list[str] | None = None,                                # 在指定节点前暂停（人机协作）
    interrupt_after: list[str] | None = None,                                 # 在指定节点后暂停
    debug: bool = False,                                                      # 调试模式
    name: str | None = None,                                                  # Agent 图名称（便于调试与多智能体子图识别）
) -> CompiledStateGraph: ...
```

创建 Agent 时，通常围绕**模型（Agent 的推理大脑）**、**可调用工具**、**系统提示词**等参数进行配置，更多参数可参考 [create_agent 官方 API 文档](https://reference.langchain.com/python/langchain/agents/factory/create_agent)。

模型是 Agent 的“大脑”，负责决策和推理。根据传入 `create_agent()` 方式的不同，主要分为以下两种方式：

### 2.1 传入模型字符串

直接传入模型字符串标识符时，Agent 会在内部通过 `init_chat_model()` 自动初始化模型对象：

```python title = "01.Agent的基本用法.ipynb"
from dotenv import load_dotenv
from IPython.display import Image, display
from langchain.agents import create_agent

load_dotenv(override=True)

agent = create_agent(
    model="deepseek:deepseek-flash"
)

print(type(agent))
display(Image(agent.get_graph().draw_mermaid_png()))
```

运行结果：

```
<class 'langgraph.graph.state.CompiledStateGraph'>
```

![仅传入模型时的 Agent 状态图结构](/assets/image/code/python/langchain/agents/state-graph-model-only.png)

由输出可知，`agent` 本质上是 LangGraph 的 `CompiledStateGraph` 实例，底层实现是一个状态图结构。从可视化结果可以看到，仅传入模型时，图结构只包含 `__start__` → `model` → `__end__` 节点。

### 2.2 传入模型对象

当需要显式指定 `base_url`、`api_key`、`temperature`、`timeout` 等参数（或使用自定义代理端点）时，可以先通过 `init_chat_model()` 或具体模型类实例化模型对象，再传给 `create_agent()`：

```python title = "01.Agent的基本用法.ipynb"
import os
from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model

load_dotenv(override=True)

DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL")

model = init_chat_model(
    model="deepseek-flash",
    model_provider="deepseek",
    api_key=DEEPSEEK_API_KEY,
    base_url=DEEPSEEK_BASE_URL
)

agent = create_agent(
    model=model
)

print(type(agent))
```

运行结果：

```
<class 'langgraph.graph.state.CompiledStateGraph'>
```

## 3.如何调用 Agent

`agent.invoke()` 是 Agent 最基本的同步调用方法，它会阻塞程序执行直到返回最终结果：

### 3.1 输入与输出结构

- **输入**：传入参数为字典类型，通过 `messages` 字段传递消息列表，例如 `{"messages": [{"role": "...", "content": "..."}]}`。
- **输出**：通过 `invoke()` 调用 Agent，底层可能会经历多轮交互，返回的同样是包含完整**消息列表**的字典，所有历史与回复消息均保存在 `messages` 字段的值中。

```python
response = agent.invoke({"messages": [...]})

# response 是字典类型
{
    "messages": [
        HumanMessage(...),       # 用户问题
        AIMessage(...),          # AI 工具调用
        ToolMessage(...),        # 工具返回结果
        AIMessage(...)           # 最终回答 ← 通常取这个
    ]
}

# 获取最终回答
final_answer = response["messages"][-1].content
```

### 3.2 同步调用示例

以下示例均复用上一小节已初始化好的 `agent` 对象。

**示例 1：基础单轮调用（支持字符串简写）**

传入 `messages` 列表时，既可以传入标准消息字典（如 `{"role": "user", "content": "你好"}`），也可以直接传入纯字符串，框架会自动将其封装为 `HumanMessage`：

```python title = "01.Agent的基本用法.ipynb"
from rich import print as rprint

response = agent.invoke({
    "messages": [
        "你好"
    ]
})

rprint(response)
```

运行结果：

```
{
    'messages': [
        HumanMessage(
            content='你好',
            additional_kwargs={},
            response_metadata={},
            id='c525422e-1f27-4847-9157-b911235c428d'
        ),
        AIMessage(
            content='你好！很高兴见到你。有什么我可以帮你的吗？无论是回答问题、聊天，还是需要帮忙处理文字、分析问题
，都可以跟我说。😊',
            additional_kwargs={
                'refusal': None,
                'reasoning_content': 'The user just said "你好" (Hello) in Chinese. I should respond warmly in
Chinese and offer to help.'
            },
            response_metadata={
                'token_usage': {
                    'completion_tokens': 56,
                    'prompt_tokens': 31,
                    'total_tokens': 87,
                    'completion_tokens_details': {
                        'accepted_prediction_tokens': None,
                        'audio_tokens': None,
                        'reasoning_tokens': 24,
                        'rejected_prediction_tokens': None
                    },
                    'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 0},
                    'prompt_cache_hit_tokens': 0,
                    'prompt_cache_miss_tokens': 31
                },
                'model_provider': 'deepseek',
                'model_name': 'deepseek-flash',
                'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
                'id': 'c1a139d9-57ad-470b-a504-a73d1a8d6964',
                'finish_reason': 'stop',
                'logprobs': None
            },
            id='lc_run--01a2604d-5429-7094-9fb7-793952561f91-0',
            tool_calls=[],
            invalid_tool_calls=[],
            usage_metadata={
                'input_tokens': 31,
                'output_tokens': 56,
                'total_tokens': 87,
                'input_token_details': {'cache_read': 0},
                'output_token_details': {'reasoning': 24}
            }
        )
    ]
}
```

**示例 2：带 `system` 角色的多消息调用**

每条消息通常包含 `role`（如 `"system"`、`"user"`、`"assistant"`、`"tool"`）和 `content`。在列表开头加入 `"system"` 角色消息，即可为当前调用设定 Agent 的行为风格与身份：

```python title = "01.Agent的基本用法.ipynb"
response = agent.invoke({
    "messages": [
        {"role": "system", "content": "你是一位精通数学的老师，擅长以通俗易懂的方式讲解数学问题"},
        {"role": "user", "content": "100 + 20 * 3 = ?"}
    ]
})

rprint(response)
```

运行结果：

```
{
    'messages': [
        SystemMessage(
            content='你是一位精通数学的老师，擅长以通俗易懂的方式讲解数学问题',
            additional_kwargs={},
            response_metadata={},
            id='9889505d-0484-4ab9-b244-17a64200c417'
        ),
        HumanMessage(
            content='100 + 20 * 3 = ?',
            additional_kwargs={},
            response_metadata={},
            id='6d097f6c-2181-45e7-83d2-6ee5d0b58c15'
        ),
        AIMessage(
            content='根据运算顺序，先算乘法：\n\n20 × 3 = 60\n\n再算加法：\n\n100 + 60 = 160\n\n所以：\n\n**100 +
20 * 3 = 160**',
            additional_kwargs={
                'refusal': None,
                'reasoning_content': 'We need answer math. Need maybe explain order operations. 100+20*3 =
100+60=160. Need concise. Chinese.'
            },
            response_metadata={
                'token_usage': {
                    'completion_tokens': 73,
                    'prompt_tokens': 53,
                    'total_tokens': 126,
                    'completion_tokens_details': {
                        'accepted_prediction_tokens': None,
                        'audio_tokens': None,
                        'reasoning_tokens': 30,
                        'rejected_prediction_tokens': None
                    },
                    'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 0},
                    'prompt_cache_hit_tokens': 0,
                    'prompt_cache_miss_tokens': 53
                },
                'model_provider': 'deepseek',
                'model_name': 'deepseek-flash',
                'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
                'id': '055551dd-9849-4655-9ce1-74aed861fcbd',
                'finish_reason': 'stop',
                'logprobs': None
            },
            id='lc_run--01a2604f-1803-736c-af99-2fb555115617-0',
            tool_calls=[],
            invalid_tool_calls=[],
            usage_metadata={
                'input_tokens': 53,
                'output_tokens': 73,
                'total_tokens': 126,
                'input_token_details': {'cache_read': 0},
                'output_token_details': {'reasoning': 30}
            }
        )
    ]
}
```

::: tip 小结
实际业务开发中，通常通过 `response["messages"][-1].content` 提取最终回答文本；而 `response["messages"]` 本身保留了从系统设定、用户输入到后续工具调用与回复的完整消息链路，便于调试与上下文追踪。
:::
