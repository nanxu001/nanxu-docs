---
title: 工具的定义
icon: fas:wrench
order: 2
---

在 LangChain 中定义工具主要有两种方式：一种是**直接使用普通 Python 函数**，另一种是**使用 `@tool` 装饰器**（推荐）。前者有助于理解底层如何把函数解析为模型所需的工具 Schema，后者则提供了更简洁的声明、校验与调用能力。

## 1.方式 1：使用普通函数（不使用 @tool）

### 1.1 模型绑定工具并发送请求

```python title = "02.不使用@tool的方式调用工具.ipynb"
# 模型的初始化
from langchain.chat_models import init_chat_model
from dotenv import load_dotenv
from rich import print as rprint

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

# 声明一个函数（工具）
def get_weather(city: str):
    return f"{city}天气晴朗~~"

# 将函数绑定在模型上
model_with_tools = model.bind_tools([get_weather])

response = model_with_tools.invoke("北京的天气怎么样")
rprint(response)
```

运行结果：

```
AIMessage(
    content='',
    additional_kwargs={
        'refusal': None,
        'reasoning_content': 'We need answer user in Chinese. Need call weather tool Beijing.'
    },
    response_metadata={
        'token_usage': {
            'completion_tokens': 52,
            'prompt_tokens': 285,
            'total_tokens': 337,
            'completion_tokens_details': {
                'accepted_prediction_tokens': None,
                'audio_tokens': None,
                'reasoning_tokens': 13,
                'rejected_prediction_tokens': None
            },
            'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 128},
            'prompt_cache_hit_tokens': 128,
            'prompt_cache_miss_tokens': 157
        },
        'model_provider': 'deepseek',
        'model_name': 'deepseek-flash',
        'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
        'id': 'be6bc4f8-0acf-4d1c-9754-f4968f5bc0e4',
        'finish_reason': 'tool_calls',
        'logprobs': None
    },
    id='lc_run--01a208be-f355-778f-a74c-c96e9d393d80-0',
    tool_calls=[
        {
            'name': 'get_weather',
            'args': {'city': '北京'},
            'id': 'call_00_xtibrYgTbhWcLt6w2ML58068',
            'type': 'tool_call'
        }
    ],
    invalid_tool_calls=[],
    usage_metadata={
        'input_tokens': 285,
        'output_tokens': 52,
        'total_tokens': 337,
        'input_token_details': {'cache_read': 128},
        'output_token_details': {'reasoning': 13}
    }
)
```

### 1.2 工具描述的各部分详解

#### 1.2.1 底层解析：convert_to_openai_tool

执行 `model.bind_tools([get_weather])`，底层最终会调用 `convert_to_openai_tool` 生成工具描述。所以我们可以直接调用后者查看解析后的工具描述。

```python title = "02.不使用@tool的方式调用工具.ipynb"
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

def get_weather(city: str):
    return f"{city}天气晴朗~~"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '',
        'parameters': {
            'properties': {
                'city': {
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

::: info 字段结果说明
1. `type`：定义当前数据节点的数据类型，常见类型有 `string`、`number`、`integer`、`boolean`、`object`、`array`、`null`，其中 `object` 即表示 JSON 对象。
2. `properties`：用于定义 JSON 对象（`object`）中可以包含哪些属性（键），以及每个属性对应的值类型和说明。
3. `required`：当 `type` 为 `"object"` 时使用，是一个数组，列出对象中必须存在的属性名。
:::

**问题：为什么不使用 @tool 装饰器修饰的函数，也可以理解为工具呢？**

查看 `convert_to_openai_tool` 底层调用的 `convert_to_openai_function` 源码：

```python title = "function_calling.py"
# 节选自 convert_to_openai_function(...)
elif isinstance(function, langchain_core.tools.base.BaseTool):
    oai_function = cast("dict", _format_tool_to_openai_function(function))
elif callable(function):
    oai_function = cast(
        "dict", _convert_python_function_to_openai_function(function)
    )
```

相当于加了 `@tool` 修饰的函数走上面的分支，未加 `@tool` 修饰的普通函数走下面的分支；后者会基于函数签名和 `docstring` 生成 Pydantic 模式的描述，再转换为规范的工具 Schema（`tool_schema`）。

#### 1.2.2 工具描述：description

`convert_to_openai_tool` 会从 `docstring`（文档字符串）加载工具的描述信息，上面的案例中，`docstring` 为空，所以抽取的 `description` 为空。

::: info 说明
`docstring`（文档字符串）使用三个双引号（`"""..."""`）表示开始和结束。
:::

```python title = "02.不使用@tool的方式调用工具.ipynb"
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

def get_weather(city: str):
    """
    查询城市的天气
    """
    return f"{city}天气晴朗~~"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '查询城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

#### 1.2.3 参数描述说明

`convert_to_openai_tool` 会从 `docstring` 加载参数说明，这里的 `docstring` 必须遵循 **Google 风格**。

- Google 风格 `docstring` 说明：https://google.github.io/styleguide/pyguide.html

- Google 风格 `docstring` 示例：https://www.sphinx-doc.org/en/master/usage/extensions/example_google.html

- Python docstring 通用约定：https://peps.python.org/pep-0257/

基础用法不必完整阅读规范，只需要按照下面的示例仿写即可。

```python title = "02.不使用@tool的方式调用工具.ipynb"
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

def get_weather(city: str):
    """
    查询城市的天气

    Args:
        city: 具体的城市

    Returns:
        返回城市的天气
    """
    return f"{city}天气晴朗~~"

rprint(convert_to_openai_tool(get_weather))
```

使用 `Args:`、`Returns:`、`Raises:` 等关键字，这种方式可读性强。Agent 通过工具的这些注释来理解工具的用途和调用时机，因此清晰、准确的文档字符串是工具能被正确调用的前提。

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '查询城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'description': '具体的城市',
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

大模型依赖 `docstring` 来理解工具的用途和参数含义，下面对比模糊写法与清晰写法：

```python
# ❌ 不好：太模糊
def tool1(x: str) -> str:
    """做一些事情"""
    ...
```

```python
# ✅ 好：清晰明确
def search_products(query: str) -> str:
    """
    在产品数据库中搜索产品

    Args:
        query: 搜索关键词，如"笔记本电脑"、"手机"

    Returns:
        产品列表的 JSON 字符串
    """
    ...
```

#### 1.2.4 参数类型说明

参数类型来源于函数的类型注解。

```python title = "02.不使用@tool的方式调用工具.ipynb"
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

def get_weather(city):
    """
    查询城市的天气
    """
    return f"{city}天气晴朗~~"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '查询城市的天气',
        'parameters': {
            'properties': {
                'city': {}
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

删除了参数类型注解，则工具描述中不包含参数类型说明。

::: warning 注意
如果 `docstring` 中包含参数说明，则对应的参数必须有类型注解，否则报错。
:::

```python title = "02.不使用@tool的方式调用工具.ipynb"
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

def get_weather(city):
    """
    查询城市的天气

    Args:
        city: 具体的城市
    """
    return f"{city}天气晴朗~~"

rprint(convert_to_openai_tool(get_weather))
```

报错如下：

```
ValueError: Arg city in docstring not found in function signature.
```

#### 1.2.5 参数默认值与必填项

如果参数没有默认值，则会包含在 `required` 列表中。

反之，则参数的描述信息会包含 `default` 字段，并且**不会**出现在 `required` 列表中。

```python title = "02.不使用@tool的方式调用工具.ipynb"
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

def get_weather(city: str = "北京"):
    """
    查询城市的天气

    Args:
        city: 具体的城市
    """
    return f"{city}天气晴朗~~"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '查询城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'default': '北京',
                    'description': '具体的城市',
                    'type': 'string'
                }
            },
            'type': 'object'
        }
    }
}
```

目前只有一个参数，且设置了默认值，所以 `required` 字段被移除了。

```python title = "02.不使用@tool的方式调用工具.ipynb"
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

def get_weather(dt: str, city: str = "北京"):
    """
    查询城市的天气

    Args:
        city: 具体的城市
        dt: 时间
    """
    return f"{city}天气晴朗~~"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '查询城市的天气',
        'parameters': {
            'properties': {
                'dt': {
                    'description': '时间',
                    'type': 'string'
                },
                'city': {
                    'default': '北京',
                    'description': '具体的城市',
                    'type': 'string'
                }
            },
            'required': ['dt'],
            'type': 'object'
        }
    }
}
```

## 2.方式 2：使用 @tool 装饰器（推荐）

使用 `@tool` 装饰器修饰，可以自动将普通 Python 函数转化为智能体可调用的工具。

此方式**最直接**，代码量极少，非常适合快速验证想法或创建参数简单的工具。

### 2.1 自定义工具描述：description

#### 2.1.1 默认行为：从 docstring 提取

在 `bind_tools()` 调用时，先将函数封装为 `BaseTool` 类型的对象，再传递给 `convert_to_openai_tool` 函数，生成工具的描述。

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

@tool
def get_weather(city: str):
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

`@tool` 会从 `docstring` 生成描述信息，同样要求遵循 **Google 风格 `docstring` 规范**。如果没有 `docstring` 则报错，如下：

```
ValueError: Function must have a docstring if description not provided.
```

补充 `docstring`：

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

@tool
def get_weather(city: str):
    """
    获取城市的天气
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '获取城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

#### 2.1.2 显式覆盖：使用 description 参数

`@tool` 的参数 `description` 可以更改工具描述，优先级高于 `docstring` 的函数说明。

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

@tool(description="获取具体城市的天气情况")
def get_weather(city: str):
    """
    获取城市的天气
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '获取具体城市的天气情况',
        'parameters': {
            'properties': {
                'city': {
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

#### 2.1.3 解析参数说明：parse_docstring=True

当我们没有向 `@tool` 传递 `description` 参数时，默认情况下，`tool` 会将 `docstring` 整体视为 `description`，如下：

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

@tool
def get_weather(city: str):
    """
    获取城市的天气

    Args:
        city: 城市
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '获取城市的天气\n\nArgs:\n    city: 城市',
        'parameters': {
            'properties': {
                'city': {
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

通过将 `parse_docstring` 设置为 `True`，`docstring` 会被解析，填充到相应的字段描述中。

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

@tool(parse_docstring=True)
def get_weather(city: str):
    """
    获取城市的天气

    Args:
        city: 城市
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '获取城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'description': '城市',
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

::: warning 注意
不使用 `@tool` 装饰器时，`docstring` 不合法会被视为普通文本作为 `description`；但如果使用了 `@tool(parse_docstring=True)` 且 `docstring` 不符合 Google 风格（例如 `Args:` 前缺少空行），将会抛出异常 `ValueError: Found invalid Google-Style docstring.`。
:::

### 2.2 更改工具名称：name_or_callable

默认情况下使用函数名作为工具名称，但可以向 `@tool` 传参 `name_or_callable` 以更改工具名称。此外，`name_or_callable` 参数名也可以省略，直接写成 `@tool("getWeather")`。

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

@tool(parse_docstring=True, name_or_callable="getWeather")
def get_weather(city: str):
    """
    获取城市的天气

    Args:
        city: 城市
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'getWeather',
        'description': '获取城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'description': '城市',
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

::: info 说明
开发中，习惯使用函数名作为工具名称，不推荐自定义工具名称。此外，不要使用 `config` 或 `runtime` 作为参数名，这些是 LangChain 内部保留的。
:::

### 2.3 自定义 args_schema

#### 2.3.1 方式 1：使用 Pydantic 模型定义

当工具的参数变得复杂，需要**枚举值**、**范围限制**或**更复杂的业务逻辑验证**时，Pydantic 模型是理想的选择，它提供强大的类型检查和数据验证。

使用 Pydantic 的主要优势在于能够**精确控制工具参数的格式和验证规则**，让大模型更准确地理解如何调用工具。

**① BaseModel 基类**

通过继承核心基类 `BaseModel` 定义数据模型，从而声明字段结构、类型约束、默认值以及校验规则。

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint
from pydantic import BaseModel

class WeatherInput(BaseModel):
    city: str

@tool(args_schema=WeatherInput)
def get_weather(city: str):
    """
    获取城市的天气
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '获取城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'type': 'string'
                }
            },
            'required': ['city'],
            'type': 'object'
        }
    }
}
```

**② Field**

`Field()`：用来“**定制字段**”的函数，可用于设置默认值、描述等。

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint
from pydantic import BaseModel, Field

class WeatherInput(BaseModel):
    city: str = Field(
        description="具体的城市",
        default="北京"
    )

@tool(args_schema=WeatherInput)
def get_weather(city: str):
    """
    获取城市的天气
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '获取城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'default': '北京',
                    'description': '具体的城市',
                    'type': 'string'
                }
            },
            'type': 'object'
        }
    }
}
```

**③ Literal**

可以使用 `Literal` 类型限定参数为固定选项。

`Literal`：表示字段不能是任意某种类型的值，而只能是几个固定字面量之一。

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint
from pydantic import BaseModel, Field
from typing import Literal

class WeatherInput(BaseModel):
    city: str = Field(
        description="具体的城市",
        default="北京"
    )
    unit: Literal["celsius", "fahrenheit"]
    include_forecast: bool = Field(
        description="是否包含未来五天的天气",
        default=False
    )

@tool(args_schema=WeatherInput)
def get_weather(city: str, unit: str = "celsius", include_forecast: bool = False):
    """
    获取城市的天气
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '获取城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'default': '北京',
                    'description': '具体的城市',
                    'type': 'string'
                },
                'unit': {
                    'enum': ['celsius', 'fahrenheit'],
                    'type': 'string'
                },
                'include_forecast': {
                    'default': False,
                    'description': '是否包含未来五天的天气',
                    'type': 'boolean'
                }
            },
            'required': ['unit'],
            'type': 'object'
        }
    }
}
```

#### 2.3.2 方式 2：使用 JSON Schema 定义

在 LangChain 中，还可以直接使用 **JSON Schema 字典**来定义工具的参数模式。这种方式提供了极大的灵活性。

因为工具参数模式可以基于数据库配置或用户输入在**运行时动态生成**，所以这种方式特别适合参数结构需要动态生成的场景。传入字典后，大模型看到的 `parameters` 结构完全由该字典决定。

```python title = "03.使用@tool装饰器定义工具.ipynb"
from langchain_core.tools import tool
from langchain_core.utils.function_calling import convert_to_openai_tool
from rich import print as rprint

json_schema = {
    'properties': {
        'city': {'default': '北京', 'description': '具体的城市', 'type': 'string'},
        'unit': {'enum': ['celsius', 'fahrenheit'], 'type': 'string'},
        'include_forecast': {
            'default': False,
            'description': '是否包含未来五天的天气',
            'type': 'boolean'
        }
    },
    'required': ['unit'],
    'type': 'object'
}

@tool(args_schema=json_schema)
def get_weather(city: str, unit: str = "celsius", include_forecast: bool = False):
    """
    获取城市的天气
    """
    return f"{city}天气晴朗"

rprint(convert_to_openai_tool(get_weather))
```

运行结果：

```
{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '获取城市的天气',
        'parameters': {
            'properties': {
                'city': {
                    'default': '北京',
                    'description': '具体的城市',
                    'type': 'string'
                },
                'unit': {
                    'enum': ['celsius', 'fahrenheit'],
                    'type': 'string'
                },
                'include_forecast': {
                    'default': False,
                    'description': '是否包含未来五天的天气',
                    'type': 'boolean'
                }
            },
            'required': ['unit'],
            'type': 'object'
        }
    }
}
```

### 2.4 定义方式选型小结

| 定义方式 | 适用场景 | 核心特点 |
| :---: | :---: | :---: |
| 普通函数（不使用 `@tool`） | 快速测试、极简函数 | 无需额外装饰器，依赖函数签名和 Google 风格 `docstring` 自动生成 Schema |
| `@tool` + `parse_docstring=True` | 常规业务工具（推荐） | 代码量少，可直接 `invoke(tool_call)` 返回 `ToolMessage`，适合参数简单的场景 |
| `@tool(args_schema=BaseModel)` | 复杂校验、枚举/范围约束 | 借助 Pydantic（`Field`、`Literal` 等）提供强类型校验与清晰的参数约束 |
| `@tool(args_schema=dict)` | 动态配置、运行时生成参数 | 通过 JSON Schema 字典直接控制工具 `parameters`，适合参数结构不固定的场景 |
