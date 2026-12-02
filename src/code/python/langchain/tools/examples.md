---
title: 应用案例
icon: fas:laptop-code
order: 3
---

本节通过多个完整示例，串联工具定义、模型绑定、手动执行工具与回传 `ToolMessage` 的端到端流程。

以下案例均基于同一个已初始化好的 `model`：

```python title = "04.工具的应用案例.ipynb"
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

## 1.单工具调用：使用 args_schema

通过 `args_schema` 配合 Pydantic 模型，可以为工具提供明确的参数类型、默认值与字段描述信息。

工具的定义：

```python title = "04.工具的应用案例.ipynb"
from langchain_core.tools import tool
from pydantic import BaseModel, Field

class WeatherSchema(BaseModel):
    city: str = Field(
        description="具体的城市",
        default="北京"
    )
    if_forecast: bool = Field(
        description="是否包含明日天气",
        default=False
    )

# 定义工具
@tool("get_weather_and_forecast", description="查询当日的天气，可以包含明天的天气预报", args_schema=WeatherSchema)
def get_weather(city: str, if_forecast: bool):
    res = f"{city}今天天气不错"

    if if_forecast:
        res += "\n明天下雨"

    return res
```

绑定与模拟调用：

```python title = "04.工具的应用案例.ipynb"
from langchain_core.messages import HumanMessage, BaseMessage

# 将工具绑定到模型上
model_with_tools = model.bind_tools([get_weather])

# 维护消息列表
messages: list[BaseMessage] = [HumanMessage("今天深圳的天气怎么样？明天呢？")]

# 调用模型，得到响应：AIMessage
response = model_with_tools.invoke(messages)

messages.append(response)

# 获取响应中的 tool_calls 字段信息
tool_calls = response.tool_calls

for tool_call in tool_calls:
    if tool_call["name"] == "get_weather_and_forecast":
        # 调用工具（因为大模型不能主动调用工具，所以需要我们主动调用工具执行）
        # 调用完返回 ToolMessage 的实例
        tool_message = get_weather.invoke(tool_call)
        messages.append(tool_message)

# 仅单轮汇总回答且无需再次调用工具时，可直接用 model.invoke(messages)
final_response = model.invoke(messages)

# 添加到消息列表中
messages.append(final_response)

# 遍历消息列表
for message in messages:
    message.pretty_print()
```

运行结果：

```
================================ Human Message =================================

今天深圳的天气怎么样？明天呢？
================================== Ai Message ==================================
Tool Calls:
  get_weather_and_forecast (call_00_BG6uhRrDxXXOvHNAEpxn3003)
 Call ID: call_00_BG6uhRrDxXXOvHNAEpxn3003
  Args:
    city: 深圳
    if_forecast: True
================================= Tool Message =================================
Name: get_weather_and_forecast

深圳今天天气不错
明天下雨
================================== Ai Message ==================================

深圳今天天气不错；明天有雨，出门记得带伞。
```

## 2.单工具调用：撰写 docstring

可以在 `docstring` 中撰写参数的描述信息，此时参数默认值和类型都要通过函数签名传递。

工具的定义：

```python title = "04.工具的应用案例.ipynb"
from langchain_core.tools import tool

# 定义工具
@tool("get_weather_and_forecast", parse_docstring=True)
def get_weather(city: str = "北京", if_forecast: bool = False):
    """
    查询当日的天气，可以包含明天的天气预报

    Args:
        city: 城市名称
        if_forecast: 是否包含明天的天气
    """
    res = f"{city}今天天气不错"

    if if_forecast:
        res += "\n明天下雨"

    return res
```

::: warning 注意
要正确解析 `docstring` 中的参数说明，必须在 `@tool` 中将 `parse_docstring` 设置为 `True`。
:::

绑定与模拟调用：

```python title = "04.工具的应用案例.ipynb"
from langchain_core.messages import HumanMessage, BaseMessage

# 将工具绑定到模型上
model_with_tools = model.bind_tools([get_weather])

# 维护消息列表
messages: list[BaseMessage] = [HumanMessage("今天深圳的天气怎么样？明天呢？")]

# 调用模型，得到响应：AIMessage
response = model_with_tools.invoke(messages)

messages.append(response)

# 获取响应中的 tool_calls 字段信息
tool_calls = response.tool_calls

for tool_call in tool_calls:
    if tool_call["name"] == "get_weather_and_forecast":
        # 调用工具（因为大模型不能主动调用工具，所以需要我们主动调用工具执行）
        # 调用完返回 ToolMessage 的实例
        tool_message = get_weather.invoke(tool_call)
        messages.append(tool_message)

# 仅单轮汇总回答且无需再次调用工具时，可直接用 model.invoke(messages)
final_response = model.invoke(messages)

# 添加到消息列表中
messages.append(final_response)

# 遍历消息列表
for message in messages:
    message.pretty_print()
```

运行结果：

```
================================ Human Message =================================

今天深圳的天气怎么样？明天呢？
================================== Ai Message ==================================
Tool Calls:
  get_weather_and_forecast (call_00_xVLRVbqmfu5fQ7Ldssf87718)
 Call ID: call_00_xVLRVbqmfu5fQ7Ldssf87718
  Args:
    city: 深圳
    if_forecast: True
================================= Tool Message =================================
Name: get_weather_and_forecast

深圳今天天气不错
明天下雨
================================== Ai Message ==================================

深圳的天气情况如下：

- **今天**：天气不错 ☀️
- **明天**：有雨 🌧️，出门记得带伞

（目前返回的信息比较简略，如果你需要具体气温、降雨时段等细节，建议再查看实时天气预报。）
```

## 3.多工具与循环调用

大模型只负责单轮推理与决策，不会自动执行工具，也不会自动进入下一轮推理。当任务可能涉及多轮工具调用（或不确定需要调用几次工具）时，需要由开发者通过循环持续处理 `tool_calls` 并回传 `ToolMessage`，直到模型不再请求调用工具为止。

```python title = "04.工具的应用案例.ipynb"
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage

# 1.定义工具
# 定义股票查询工具
@tool(parse_docstring=True)
def get_stock_price(company: str, timeframe: str = "today") -> str:
    """获取指定公司的股票价格信息

    Args:
        company: 公司名称（如：苹果公司, 微软公司, 谷歌公司）
        timeframe: 时间范围（today-今日, week-本周, month-本月）
    """
    # 模拟股票数据
    mock_data = {
        "苹果公司": {"today": 185.20, "week": 183.50, "month": 180.75},
        "微软公司": {"today": 415.86, "week": 412.30, "month": 405.42},
        "谷歌公司": {"today": 15.42, "week": 15.20, "month": 14.85}
    }

    if company in mock_data:
        price = mock_data[company].get(timeframe, "未知时间范围")
        return f"{company} {timeframe}价格: {price}美元"
    else:
        return f"未找到股票代码 {company} 的数据"

# 定义新闻搜索工具
@tool(parse_docstring=True)
def search_news(company: str) -> str:
    """搜索指定公司的财经新闻

    Args:
        company: 公司名称

    Returns:
        公司的财经新闻，每个新闻占一行
    """
    # 模拟新闻数据
    mock_news = {
        "苹果公司": [
            "苹果发布新款iPhone，股价上涨3%",
            "苹果与欧盟达成反垄断和解协议",
            "苹果将在印度扩大生产规模"
        ],
        "微软公司": [
            "微软Azure云业务季度增长超预期",
            "微软完成对Nuance的收购",
            "微软推出新一代AI助手Copilot"
        ],
        "谷歌公司": [
            "谷歌发布新AI模型，性能提升20%",
            "谷歌与OpenAI合作，开发新的AI助手",
            "谷歌在欧洲展开AI研究项目"
        ]
    }

    news_list = mock_news.get(company, [f"未找到{company}的相关新闻"])
    return "\n".join(news_list)

# 2.绑定工具
tools = [get_stock_price, search_news]
model_with_tools = model.bind_tools(tools)

message_list = []
human_message = HumanMessage(content="苹果公司今天的股价是多少？最近有什么新闻？")
# 也可替换为以下问题测试多轮对比或无需工具的场景：
# human_message = HumanMessage(content="比较一下微软和苹果的股价")
# human_message = HumanMessage(content="腾讯最近有什么重大新闻？")
# human_message = HumanMessage(content="海水为什么是咸的？")
message_list.append(human_message)

# 3.工具调用循环
while True:
    response = model_with_tools.invoke(message_list)
    message_list.append(response)

    # 如果模型不需要调用工具，直接退出循环
    if not response.tool_calls:
        print("没有工具调用，直接返回答案")
        break

    # 4.根据模型返回的 tool_calls 执行对应工具并回传结果
    for tool_call in response.tool_calls:
        if tool_call["name"] == "get_stock_price":
            stock_result = get_stock_price.invoke(tool_call)
            message_list.append(stock_result)
        elif tool_call["name"] == "search_news":
            news_result = search_news.invoke(tool_call)
            message_list.append(news_result)
        else:
            raise ValueError(f"未知工具: {tool_call['name']}")

for msg in message_list:
    msg.pretty_print()
```

运行结果：

```
没有工具调用，直接返回答案
================================ Human Message =================================

苹果公司今天的股价是多少？最近有什么新闻？
================================== Ai Message ==================================

我来同时查询苹果公司的股价和最新新闻。
Tool Calls:
  get_stock_price (call_00_QbyhfrniP0Qjg93Bwc4w7412)
 Call ID: call_00_QbyhfrniP0Qjg93Bwc4w7412
  Args:
    company: 苹果公司
    timeframe: today
  search_news (call_01_UEbvSyKj5NY2ieeQ9QSn5104)
 Call ID: call_01_UEbvSyKj5NY2ieeQ9QSn5104
  Args:
    company: 苹果公司
================================= Tool Message =================================
Name: get_stock_price

苹果公司 today价格: 185.2美元
================================= Tool Message =================================
Name: search_news

苹果发布新款iPhone，股价上涨3%
苹果与欧盟达成反垄断和解协议
苹果将在印度扩大生产规模
================================== Ai Message ==================================

以下是苹果公司的最新信息：

## 📈 股价
- **今日股价：185.20 美元**

## 📰 近期新闻
1. **发布新款 iPhone，股价上涨 3%**：新产品发布带动市场情绪，是今日股价上涨的主要推动因素。
2. **与欧盟达成反垄断和解协议**：这一监管风险悬而未决的问题得以化解，有助于减轻欧洲业务的不确定性。
3. **将在印度扩大生产规模**：这一举措延续供应链多元化战略，可以降低对单一产地的依赖。

**小结**：股价上涨与新款 iPhone 发布直接相关，同时欧盟和解与印度扩产这两个消息也属于偏正面的中长期因素。

需要我进一步查看本周或本月的股价走势，或者对比其他科技公司的表现吗？
```

::: tip 提示
- 案例 1、2 演示的是单轮确定调用，适合工具调用完成后直接汇总回答；本节的 `while True` 循环则能自动应对“单轮并行调用多个工具”“多轮连续调用”以及“无需调用工具”等场景。
- 在生产环境中，建议为循环增加最大迭代次数限制（如 `max_iterations`）以防模型异常陷入死循环；而这种“推理 → 执行工具 → 回传 `ToolMessage` → 再推理”的循环，正是后续 **Agent（智能体）** 自动帮我们托管的核心机制。
:::
