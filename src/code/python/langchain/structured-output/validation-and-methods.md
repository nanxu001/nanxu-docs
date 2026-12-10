---
title: 类型校验与获取方式
icon: fas:shield-halved
order: 3
---

## 1.类型校验

本节通过模拟服务端返回异常字段的数据，验证不同 Schema 定义方式在数据格式不匹配时的处理差异。

### 1.1 构建 Fake Server

构造一个虚拟的 DeepSeek 服务端，客户端接收到的响应是**人为构造**的，主要目的是观察不同模式下 LangChain 会如何从响应字段中抽取数据，以及是否会触发校验异常。

服务端模拟代码如下：

```python title = "05.fake_server.py"
import json
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

class FakeDeepSeekHandler(BaseHTTPRequestHandler):
    def do_POST(self):
        content_length = int(self.headers.get("Content-Length", 0))
        raw_body = self.rfile.read(content_length).decode("utf-8")

        print("\n" + "=" * 100)

        json_body = None
        try:
            json_body = json.loads(raw_body)
            print("[JSON BODY]")
            print(json.dumps(json_body, ensure_ascii=False, indent=2))
        except Exception as e:
            print("[JSON PARSE ERROR]")
            print(repr(e))

        # 固定返回包含错误字段名的 tool_calls 响应
        response = {
            "id": "chatcmpl-test",
            "object": "chat.completion",
            "created": int(time.time()),
            "model": "any",
            "choices": [
                {
                    "index": 0,
                    "message": {
                        "role": "assistant",
                        "content": "",
                        "tool_calls": [
                            {
                                "id": "call_1",
                                "type": "function",
                                "function": {
                                    "name": json_body["tools"][0]["function"]["name"],
                                    "arguments": json.dumps(
                                        {'title1': '盗梦空间', 'year2': 2010,
                                         'director': '克里斯托弗·诺兰',
                                         'rating': 9.3},
                                        ensure_ascii=False
                                    )
                                }
                            }

                        ]
                    },
                    "finish_reason": "stop"
                }
            ],
            "usage": {
                "prompt_tokens": 1,
                "completion_tokens": 1,
                "total_tokens": 2
            }
        }

        print("\n" + "=" * 100)
        print("[RESPONSE]")
        print(json.dumps(response, ensure_ascii=False, indent=2))

        body = json.dumps(response, ensure_ascii=False).encode("utf-8")

        self.send_response(200)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, format, *args):
        pass

def main():
    server = HTTPServer(("127.0.0.1", 8889), FakeDeepSeekHandler)
    print("Fake DeepSeek server running at http://127.0.0.1:8889")
    server.serve_forever()

if __name__ == "__main__":
    main()
```

这里无需关注服务端实现细节，只需注意它固定返回的 `arguments` 内容为：

```json
{
    "title1": "盗梦空间",
    "year2": 2010,
    "director": "克里斯托弗·诺兰",
    "rating": 9.3
}
```

而客户端 Schema 期望的字段为 `title`、`year`、`director`、`rating`——也就是说，**前两个字段名（`title1`、`year2`）被故意构造为不匹配**。

::: tip 运行前置说明
1. 需先在单独的终端中启动 `05.fake_server.py`（看到 `Fake DeepSeek server running at http://127.0.0.1:8889`），再运行下方客户端测试代码。
2. 客户端中的 `http_client=httpx.Client(trust_env=False)` 用于绕过系统或环境变量代理（否则请求本地回环端口时可能被代理拦截并返回 `502`）；将 `api_base` 与服务端监听地址同设为 `http://127.0.0.1:8889` 也更稳妥。
3. `api_key=SecretStr("<KEY>")` 仅用于通过客户端初始化校验，Fake Server 不会实际校验密钥（本地测试时保留或替换为任意非空字符串即可）。
:::

### 1.2 四种模式的校验

以下四个示例共用同一个指向本地 Fake Server 的 `model` 初始化对象：

```python title = "05.四种模式的验证.ipynb"
import httpx
from langchain_deepseek import ChatDeepSeek
from pydantic import SecretStr

model = ChatDeepSeek(
    model="deepseek-flash",
    api_base="http://127.0.0.1:8889",
    api_key=SecretStr("<KEY>"),
    http_client=httpx.Client(trust_env=False),
)
```

#### 1.2.1 Pydantic

```python title = "05.四种模式的验证.ipynb"
from pydantic import BaseModel, Field

class MovieModel(BaseModel):
    """电影的详细信息"""
    title: str = Field(description="电影标题")
    year: int = Field(description="电影上映年份")
    director: str = Field(description="导演")
    rating: float = Field(description="电影评分，满分十分")

structured_model = model.with_structured_output(MovieModel)
response = structured_model.invoke("给出盗梦空间的信息")
print(response)
print(type(response))
```

运行结果：

```
ValidationError: 2 validation errors for MovieModel
title
  Field required [type=missing, input_value={'title1': '盗梦空间'...诺兰', 'rating': 9.3}, input_type=dict]
    For further information visit https://errors.pydantic.dev/2.12/v/missing
year
  Field required [type=missing, input_value={'title1': '盗梦空间'...诺兰', 'rating': 9.3}, input_type=dict]
    For further information visit https://errors.pydantic.dev/2.12/v/missing
```

`Pydantic` 会在解析返回参数并实例化 `MovieModel` 时执行运行时强校验；由于缺少必需的 `title` 和 `year` 字段，直接抛出 `ValidationError`。

#### 1.2.2 TypedDict

```python title = "05.四种模式的验证.ipynb"
from typing_extensions import Annotated, TypedDict

class MovieDict(TypedDict):
    """电影的详细信息"""
    title: Annotated[str, "电影标题"]
    year: Annotated[int, "电影上映年份"]
    director: Annotated[str, "导演"]
    rating: Annotated[float, "电影评分，满分十分"]

structured_model = model.with_structured_output(MovieDict)
response = structured_model.invoke("给出盗梦空间的信息")
print(response)
print(type(response))
```

运行结果：

```
{'title1': '盗梦空间', 'year2': 2010, 'director': '克里斯托弗·诺兰', 'rating': 9.3}
<class 'dict'>
```

`TypedDict` 仅提供静态类型提示，LangChain 解析工具调用参数后不会在运行时校验字典键名是否匹配，因此原样输出 `dict` 且不报错。

#### 1.2.3 JSON Schema

```python title = "05.四种模式的验证.ipynb"
json_schema = {
    "title": "Movie",
    "description": "A movie with details",
    "type": "object",
    "properties": {
        "title": {
            "type": "string",
            "description": "The title of the movie"
        },
        "year": {
            "type": "integer",
            "description": "The year the movie was released"
        },
        "director": {
            "type": "string",
            "description": "The director of the movie"
        },
        "rating": {
            "type": "number",
            "description": "The movie's rating out of 10"
        }
    },
    "required": ["title", "year", "director", "rating"]
}

structured_model = model.with_structured_output(json_schema)
response = structured_model.invoke("给出盗梦空间的信息")
print(response)
print(type(response))
```

运行结果：

```
{'title1': '盗梦空间', 'year2': 2010, 'director': '克里斯托弗·诺兰', 'rating': 9.3}
<class 'dict'>
```

`JSON Schema` 仅用于向模型描述期望的输出结构；默认解析器只负责从工具调用参数中提取字典，不会在客户端二次按 Schema 做强校验，因此同样原样输出 `dict`。

#### 1.2.4 @dataclass

```python title = "05.四种模式的验证.ipynb"
from dataclasses import dataclass
from pydantic import Field

@dataclass
class Movie:
    """电影的详细信息"""
    title: str = Field(description="电影标题")
    year: int = Field(description="电影上映年份")
    director: str = Field(description="导演")
    rating: float = Field(description="电影评分，满分十分")

structured_model = model.with_structured_output(Movie)
response = structured_model.invoke("给出盗梦空间的信息")
print(response)
print(type(response))
```

运行结果：

```
{'title1': '盗梦空间', 'year2': 2010, 'director': '克里斯托弗·诺兰', 'rating': 9.3}
<class 'dict'>
```

`@dataclass` 模式在 LangChain 内部同样只生成工具参数 Schema 并返回普通 `dict`，不会实例化 `Movie` 或校对字段名，因此也不会抛出异常。

#### 1.2.5 小结

四种模式中，**只有 `Pydantic` 会在收到模型响应后执行运行时强校验**（字段缺失或类型不匹配时直接抛出 `ValidationError`）；`TypedDict`、`JSON Schema` 与 `@dataclass` 默认仅作结构描述，解析阶段直接透传模型返回的字典：

| 输出模式 | 实际返回值类型 | 字段不匹配时的表现 | 适用建议 |
| :---: | :---: | :---: | :---: |
| **Pydantic** | Schema 类实例 | 抛出 `ValidationError` | 生产首选，保障数据结构可靠 |
| **TypedDict** | 普通 `dict` | 不报错，原样返回错误字段 | 仅需静态类型提示、容忍透传时使用 |
| **JSON Schema** | 普通 `dict` | 不报错，原样返回错误字段 | 需动态拼接或跨端对齐 Schema 时使用 |
| **@dataclass** | 普通 `dict` | 不报错，原样返回错误字段 | 偏好标准库写法且无需强校验时使用 |

## 2.获取结构化结果方式

在前面的四种输出模式中，我们都是通过调用 `with_structured_output()` 来获取结构化结果。除了这种方式外，还可以使用传统输出解析器来实现结构化解析。下面分别介绍这两种获取方式。

### 2.1 使用 with_structured_output

这是目前**官方推荐**、**最简洁**的 API，直接由模型按 Schema 约束生成结果并返回解析后的对象。

此外，在 `with_structured_output()` 中传入 `include_raw=True` 参数，可以在返回解析结果的同时保留原始 `AIMessage`，便于查看 `token` 用量、推理过程等元数据。

```python title = "06.获取结构化结果方式.ipynb"
from langchain.chat_models import init_chat_model
from dotenv import load_dotenv
from pydantic import BaseModel, Field
from rich import print as rprint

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

class Movie(BaseModel):
    """电影信息"""
    title: str = Field(description="电影标题")
    year: int = Field(description="上映年份")
    director: str = Field(description="导演")
    rating: float = Field(description="评分（10分制）")

# 设置模型结构化输出
model_with_structure = model.with_structured_output(Movie, include_raw=True)

# 调用模型并获取结构化输出
resp = model_with_structure.invoke("给我介绍下电影《星际穿越》")

print(type(resp))
rprint(resp)
```

运行结果：

```
<class 'dict'>
{
    'raw': AIMessage(
        content='',
        additional_kwargs={
            'refusal': None,
            'reasoning_content': 'The user wants me to introduce the movie "Interstellar". I have a tool "Movie"
that takes title, year, director, rating. I should call it to get movie info, then present it. Let me call the
tool.'
        },
        response_metadata={
            'token_usage': {
                'completion_tokens': 143,
                'prompt_tokens': 360,
                'total_tokens': 503,
                'completion_tokens_details': {
                    'accepted_prediction_tokens': None,
                    'audio_tokens': None,
                    'reasoning_tokens': 48,
                    'rejected_prediction_tokens': None
                },
                'prompt_tokens_details': {'audio_tokens': None, 'cached_tokens': 128},
                'prompt_cache_hit_tokens': 128,
                'prompt_cache_miss_tokens': 232
            },
            'model_provider': 'deepseek',
            'model_name': 'deepseek-flash',
            'system_fingerprint': 'bc19ba97cbe016479903222bb1578db6',
            'id': '3efcb938-7fed-48d4-8351-9c3a369f95ee',
            'finish_reason': 'tool_calls',
            'logprobs': None
        },
        id='lc_run--01a26018-966c-74ed-a761-62e6b6683e24-0',
        tool_calls=[
            {
                'name': 'Movie',
                'args': {'title': '星际穿越', 'year': 2014, 'director': '克里斯托弗·诺兰', 'rating': 9.4},
                'id': 'call_00_ioR4QXgF8pkwIexE7pbx0341',
                'type': 'tool_call'
            }
        ],
        invalid_tool_calls=[],
        usage_metadata={
            'input_tokens': 360,
            'output_tokens': 143,
            'total_tokens': 503,
            'input_token_details': {'cache_read': 128},
            'output_token_details': {'reasoning': 48}
        }
    ),
    'parsed': Movie(title='星际穿越', year=2014, director='克里斯托弗·诺兰', rating=9.4),
    'parsing_error': None
}
```

启用 `include_raw=True` 后，返回结果是一个包含三个键的字典：

- **`raw`**：模型返回的原始 `AIMessage`，包含回复内容、工具调用及响应/用量元数据。
- **`parsed`**：解析后的结构化对象（若解析失败则为 `None`）。
- **`parsing_error`**：解析异常信息。启用 `include_raw=True` 后，即使解析或校验失败也不会直接中断调用，而是把异常对象捕获到该字段中。当前使用 `Pydantic` 时，若返回数据不符合 Schema 校验规则，此处会记录 `ValidationError`；其余三种模式默认只提取字典且不做强校验，字段不匹配时该字段仍为 `None`。

### 2.2 使用输出解析器（不推荐）

这种方式更为传统，主要依赖在提示词中手动要求模型按指定格式输出文本，再通过解析器转换。

其流程为：**提示词指导（引导生成指定格式）** → **模型生成文本** → **解析器转换**。

以下示例复用上一小节初始化好的 `model`：

```python title = "06.获取结构化结果方式.ipynb"
from langchain_core.output_parsers import JsonOutputParser
from langchain_core.prompts import ChatPromptTemplate
from pydantic import BaseModel, Field

# 1. 创建提示词模板
prompt_template = ChatPromptTemplate.from_messages([
    ("system", "回答用户问题，必须始终输出一个包含title(电影标题)和year(上映年份)的JSON 对象"),
    ("human", "问题：{question}")
])

# 2. 定义结构
class Movie(BaseModel):
    """电影信息"""
    title: str = Field(description="电影标题")
    year: int = Field(description="上映年份")

# 3. 创建输出解析器
parser = JsonOutputParser(pydantic_object=Movie)

# 4. 创建链并调用（与 parser.invoke(model.invoke(prompt_template.invoke(...))) 等价）
chain = prompt_template | model | parser
response = chain.invoke({"question": "介绍电影《盗梦空间》"})

print(type(response))
print(response)
```

运行结果：

```
<class 'dict'>
{'title': '盗梦空间', 'year': 2010, 'director': '克里斯托弗·诺兰', 'genre': ['科幻', '悬疑', '动作', '冒险'], 'main_cast': ['莱昂纳多·迪卡普里奥', '约瑟夫·高登-莱维特', '艾伦·佩吉', '汤姆·哈迪', '渡边谦'], 'summary': '《盗梦空间》讲述一群“盗梦者”能够进入他人梦境窃取或植入信息。主角柯布因过去经历无法回家，接受一项高风险任务：在目标潜意识中植入一个想法。随着梦境层级深入，现实与梦境的边界逐渐模糊，团队必须在时间耗尽前完成植入并安全返回。影片以复杂的梦境结构、动作场面和情感内核著称。', 'country': '美国/英国', 'language': '英语/日语/法语', 'duration_minutes': 148}
```

可以看到，虽然 `Movie` 模型只定义了 `title` 和 `year` 两个字段，但输出中仍然出现了 `director`、`genre`、`summary` 等多余字段。这是因为 `JsonOutputParser` 只负责把模型返回的 JSON 文本解析为普通 `dict`，**并不会按 Pydantic 模型做字段裁剪或运行时强校验**（同时提示词也未限制模型不能输出额外键）；如果模型输出了不合法的 JSON 文本，还会直接触发解析失败。

### 2.3 获取方式对比小结

| 获取方式 | 实现机制 | 格式稳定性与校验 | `include_raw` 支持 | 推荐程度 |
| :---: | :---: | :---: | :---: | :---: |
| **`with_structured_output()`** | 工具调用或原生 `json_schema` 约束 | 配合 `Pydantic` 可自动强校验 | 支持（可捕获 `parsing_error`） | 强烈推荐（当前首选） |
| **传统 `OutputParser`** | 提示词约束格式 + 文本解析 | 依赖模型遵循提示词，`JsonOutputParser` 无强校验 | 不原生支持（需自行处理异常） | 不推荐（仅作旧模型兜底） |
