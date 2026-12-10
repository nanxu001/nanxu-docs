---
title: 四种输出模式
icon: fas:cubes
order: 2
---

本节详细介绍 `with_structured_output()` 支持的四种结构化输出模式：`Pydantic`、`TypedDict`、`JSON Schema` 与 `@dataclass`。

以下示例均基于同一个已初始化好的 `model`：

```python title = "01.Pydantic格式的使用.ipynb"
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

## 1.Pydantic

它通过在运行时强制执行类型提示，确保数据的正确性和一致性，是**生产场景首选**。

### 1.1 基本使用

定义 Pydantic 模型时需要满足以下几个要素：

- 所有结构化输出的数据模型都必须继承 `BaseModel`；
- 使用**类型提示**：Pydantic 支持丰富的字段类型，如 `str`、`int`、`float`、`list[...]`、`Optional[...]`（或 `T | None`）等；
- 使用 `Field()` 添加字段默认值和描述，帮助 LLM 理解字段含义。

**示例 1：人物信息提取**

定义字段时建议补充清晰的 `description`：

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field

class Person(BaseModel):
    """
    人物信息
    """
    name: str = Field(description="姓名")
    age: int = Field(description="年龄")
    occupation: str = Field(description="职业")
```

LangChain 会要求 LLM 的输出必须能填充这些字段，通过 `with_structured_output()` 即可引导模型进行结构化输出：

```python title = "01.Pydantic格式的使用.ipynb"
# 创建结构化输出的大语言模型
structured_model = model.with_structured_output(Person)

result = structured_model.invoke("张三是一名30岁的软件工程师")

print(result)
print(type(result))

print(f"姓名：{result.name}")
print(f"年龄：{result.age}")
print(f"职业：{result.occupation}")
```

运行结果：

```
name='张三' age=30 occupation='软件工程师'
<class '__main__.Person'>
姓名：张三
年龄：30
职业：软件工程师
```

::: warning 注意
如果字段缺少 `description`，模型只能依赖字段名猜测含义，容易出现格式或语义偏差。
:::

**示例 2：电影信息提取**

```python title = "01.Pydantic格式的使用.ipynb"
class MovieModel(BaseModel):
    """
    电影的详细信息
    """
    title: str = Field(description="电影标题")
    year: int = Field(description="发行年份")
    director: str = Field(description="导演")
    rating: float = Field(description="电影评分，满分10分")

structured_model = model.with_structured_output(MovieModel)

result = structured_model.invoke("给出电影盗梦空间的信息")

print(result)
```

运行结果：

```
title='盗梦空间' year=2010 director='克里斯托弗·诺兰' rating=9.4
```

**示例 3：文本情感分析**

```python title = "01.Pydantic格式的使用.ipynb"
# 定义输出结构
class SentimentAnalysis(BaseModel):
    """情感分析结果"""
    sentiment: str = Field(description="情感倾向：positive/negative/neutral")
    confidence: float = Field(description="置信度，0-1之间")
    keywords: list[str] = Field(description="关键词列表")

# 绑定输出结构
structured_model = model.with_structured_output(SentimentAnalysis)

# 调用
text = "这个课程内容很实用，学到了很多知识，强烈推荐！"
result = structured_model.invoke(
    f"分析以下文本的情感：\n{text}"
)

print(f"类型: {type(result)}")
print(f"情感: {result.sentiment}")
print(f"置信度: {result.confidence}")
print(f"关键词: {result.keywords}")
```

运行结果：

```
类型: <class '__main__.SentimentAnalysis'>
情感: positive
置信度: 0.97
关键词: ['实用', '学到很多知识', '强烈推荐']
```

### 1.2 高级特性

#### 1.2.1 可选字段

**问题：LLM 未填充某些字段怎么办？**

使用 `Optional[...]`（或 `T | None`）将字段标记为可选：

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field

class Person(BaseModel):
    """
    人物信息
    """
    name: str = Field(description="姓名")
    age: int = Field(description="年龄")
    occupation: str = Field(description="职业")

# 创建结构化输出的大语言模型
structured_model = model.with_structured_output(Person)

result = structured_model.invoke("张三是一名软件工程师")

print(result)
print(type(result))
```

运行结果：

```
None
<class 'NoneType'>
```

当输入缺少必填字段 `age` 且未加 `Optional` 约束时，模型未能构造出合法的 `Person` 对象，解析结果直接返回了 `None`（部分模型则会自行编造一个占位值，例如 `age=0`）。

作为对比，将 `age` 标记为 `Optional[int]`：

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field
from typing import Optional

class Person(BaseModel):
    """
    人物信息
    """
    name: str = Field(description="姓名")
    age: Optional[int] = Field(description="年龄")
    occupation: str = Field(description="职业")

# 创建结构化输出的大语言模型
structured_model = model.with_structured_output(Person)

result = structured_model.invoke("张三是一名软件工程师")

print(result)
print(type(result))
```

运行结果：

```
name='张三' age=None occupation='软件工程师'
<class '__main__.Person'>
```

#### 1.2.2 默认值

LLM 未提供的信息会使用默认值，写法如下：

- `Field(default="默认值", description="描述")`

::: warning 注意
不同模型提供商对 `default` 字段的支持程度并不一致：有的模型会严格回填默认值，也有的模型会忽略未填字段并自行补全内容（如举例 3 场景 2 中的 `description`）。若希望可选字段在缺失时稳妥回落到 `None`，建议显式加上 `default=None`（如 `Field(default=None, description=...)`）。
:::

**举例 1：**

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field

class Person(BaseModel):
    """
    人物信息
    """
    name: str = Field(description="姓名")
    age: int = Field(default=10, description="年龄")
    occupation: str = Field(description="职业")

# 创建结构化输出的大语言模型
structured_model = model.with_structured_output(Person)

result = structured_model.invoke("张三是一名软件工程师")

print(result)
print(type(result))
```

运行结果：

```
name='张三' age=10 occupation='软件工程师'
<class '__main__.Person'>
```

**举例 2：**

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field
from typing import Optional

class Config(BaseModel):
    timeout: Optional[int] = Field(default=30, description="超时时间（单位：秒）")
    retry: bool = Field(default=False, description="是否支持重试")
    max_attempts: int = Field(default=6, description="最大重试次数")

# 测试
structured_llm = model.with_structured_output(Config)
result = structured_llm.invoke("配置要求：支持重试,最多重试5次")
print(repr(result))
```

运行结果：

```
Config(timeout=30, retry=True, max_attempts=5)
```

**举例 3：**

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field
from typing import Optional

class Product(BaseModel):
    """产品信息"""
    name: str = Field(description="产品名称")
    price: float = Field(description="价格")
    description: Optional[str] = Field(description="产品描述")
    stock: int = Field(default=100, description="库存")

# 测试
structured_llm = model.with_structured_output(Product)
print("\n场景1：完整信息")
result1 = structured_llm.invoke("iPhone 15 售价 5999 元，最新款智能手机，库存 50 台")
print(result1)

print("\n场景2：缺少描述和库存")
result2 = structured_llm.invoke("MacBook Pro 售价 12999 元")
print(result2)
```

运行结果：

```
场景1：完整信息
name='iPhone 15' price=5999.0 description='最新款智能手机' stock=50

场景2：缺少描述和库存
name='MacBook Pro' price=12999.0 description='Apple MacBook Pro 笔记本电脑' stock=100
```

#### 1.2.3 枚举类型

当字段只能取固定的几个选项时，可以使用 `Enum` 枚举类或 `Literal` 字面量进行限制。

**举例 1（语法定义）：**

```python
from enum import Enum
from pydantic import BaseModel

class Priority(str, Enum):
    LOW = "低"
    MEDIUM = "中"
    HIGH = "高"

class Task(BaseModel):
    title: str
    priority: Priority  # 只能是 LOW/MEDIUM/HIGH
```

**举例 2（完整调用）：**

```python title = "01.Pydantic格式的使用.ipynb"
from enum import Enum
from pydantic import BaseModel, Field
from typing import Optional

# 定义枚举类型
class Priority(str, Enum):
    LOW = "低"
    MEDIUM = "中"
    HIGH = "高"

class CustomerInfo(BaseModel):
    """客户信息"""
    name: str = Field(description="客户姓名")
    phone: str = Field(description="电话号码")
    email: Optional[str] = Field(description="邮箱")
    issue: str = Field(description="问题描述")
    urgency: Priority = Field(description="紧急程度")

# 测试
structured_llm = model.with_structured_output(CustomerInfo)

conversation = """
客服: 您好，请问有什么可以帮助您？
客户: 我是王小明，电话 138-1234-5678，我的订单一直没发货，很着急！
客服: 好的，我帮您查一下
"""

result = structured_llm.invoke(f"从以下客服对话中提取客户信息：\n{conversation}")

print(result)

print("\n提取结果：")
print(f"  客户: {result.name}")
print(f"  电话: {result.phone}")
print(f"  邮箱: {result.email or '未提供'}")
print(f"  问题: {result.issue}")
print(f"  紧急程度: {result.urgency.value}")
```

运行结果：

```
name='王小明' phone='138-1234-5678' email=None issue='客户反馈订单一直未发货，非常着急，要求查询处理' urgency=<Priority.HIGH: '高'>

提取结果：
  客户: 王小明
  电话: 138-1234-5678
  邮箱: 未提供
  问题: 客户反馈订单一直未发货，非常着急，要求查询处理
  紧急程度: 高
```

如果嫌单独定义一个 `Enum` 类太麻烦，也可以直接导入 `typing` 中的 `Literal`，在字段中直接限定允许的字面量取值：

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field
from typing import Literal, Optional

class CustomerInfo(BaseModel):
    """客户信息"""
    name: str = Field(description="客户姓名")
    phone: str = Field(description="电话号码")
    email: Optional[str] = Field(description="邮箱")
    issue: str = Field(description="问题描述")
    urgency: Literal["低", "中", "高"] = Field(description="紧急程度")

# 测试
structured_llm = model.with_structured_output(CustomerInfo)

conversation = """
客服: 您好，请问有什么可以帮助您？
客户: 我是王小明，电话 138-1234-5678，我的订单一直没发货，很着急！
客服: 好的，我帮您查一下
"""

result = structured_llm.invoke(f"从以下客服对话中提取客户信息：\n{conversation}")

print(result)

print("\n提取结果：")
print(f"  客户: {result.name}")
print(f"  电话: {result.phone}")
print(f"  邮箱: {result.email or '未提供'}")
print(f"  问题: {result.issue}")
print(f"  紧急程度: {result.urgency}")
```

运行结果：

```
name='王小明' phone='138-1234-5678' email=None issue='订单一直未发货，客户很着急' urgency='高'

提取结果：
  客户: 王小明
  电话: 138-1234-5678
  邮箱: 未提供
  问题: 订单一直未发货，客户很着急
  紧急程度: 高
```

常见应用场景：自动填充 CRM 系统、工单自动分类、客服辅助。

::: info Enum vs Literal 小结
- `Enum`：返回的是枚举成员对象（如 `<Priority.HIGH: '高'>`），读取实际值需访问 `.value`；适合多个模型需要复用同一套选项，或枚举本身还要附带方法/说明的场景。
- `Literal`：直接返回原始字面量值（如 `'高'`），无需额外定义类；适合单字段快速限定几个固定选项。
:::

#### 1.2.4 列表提取

**举例 1（对象列表）：**

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field

class Person(BaseModel):
    """
    人物信息
    """
    name: str = Field(description="姓名")
    age: int = Field(description="年龄")

class PersonList(BaseModel):
    """
    人物列表
    """
    people: list[Person]  # 多个 Person 对象

structured_model = model.with_structured_output(PersonList)

result = structured_model.invoke("张三 30岁，李四 40岁")

print(result)
```

运行结果：

```
people=[Person(name='张三', age=30), Person(name='李四', age=40)]
```

**举例 2（产品评论分析）：**

```python title = "01.Pydantic格式的使用.ipynb"
class Review(BaseModel):
    """产品评论"""
    product: str
    rating: int = Field(description="评分 1-5")
    pros: list[str] = Field(description="优点列表")
    cons: list[str] = Field(description="缺点列表")

structured_model = model.with_structured_output(Review)

review = structured_model.invoke("""
iPhone 17 很棒！摄像头强大，手感好。但是价格贵，没有充电器。4分。
""")

print(review)
```

运行结果：

```
product='iPhone 17' rating=4 pros=['摄像头强大', '手感好'] cons=['价格贵', '没有充电器']
```

常见应用场景：批量处理用户评论、自动生成分析报告、发现产品改进点。

**举例 3（发票信息提取）：**

```python title = "01.Pydantic格式的使用.ipynb"
class Invoice(BaseModel):
    """发票信息"""
    invoice_number: str = Field(description="发票号")
    date: str = Field(description="日期")
    total_amount: float = Field(description="总金额")
    items: list[str] = Field(description="商品")

# 测试
structured_llm = model.with_structured_output(Invoice)

invoice_text = """
发票号: INV-2024-001
日期: 2024-01-15
总金额: 1299.00
商品: MacBook Pro, AppleCare+
"""

invoice = structured_llm.invoke(f"提取发票信息：{invoice_text}")
print(invoice)
```

运行结果：

```
invoice_number='INV-2024-001' date='2024-01-15' total_amount=1299.0 items=['MacBook Pro', 'AppleCare+']
```

#### 1.2.5 嵌套结构

**举例 1（对象嵌套）：**

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field

class Address(BaseModel):
    """地点描述"""
    city: str = Field(description="城市")
    district: str = Field(description="区域")

class Company(BaseModel):
    """公司信息"""
    name: str = Field(description="公司名称")
    address: Address = Field(description="公司所在地")

structured_model = model.with_structured_output(Company)

result = structured_model.invoke("阿里巴巴在杭州的滨江区")
print(result)
```

运行结果：

```
name='阿里巴巴' address=Address(city='杭州', district='滨江区')
```

**举例 2（嵌套对象列表）：**

```python title = "01.Pydantic格式的使用.ipynb"
# 1. 定义嵌套的 Pydantic 模型
class Actor(BaseModel):
    """演员信息"""
    name: str = Field(description="演员姓名")
    role: str = Field(description="饰演的角色")

class Movie(BaseModel):
    """电影信息"""
    title: str = Field(description="电影标题")
    year: int = Field(description="上映年份")
    director: str = Field(description="导演")
    cast: list[Actor] = Field(description="演员列表")  # 定义列表字段
    rating: float = Field(description="评分")

# 2. 初始化模型并绑定输出结构
structured_model = model.with_structured_output(Movie)

# 3. 调用模型，直接获取 Movie 实例
response = structured_model.invoke("请介绍电影《盗梦空间》")

# 4. 访问嵌套数据
print(f"电影名: {response.title}")
print(f"上映年份: {response.year}")
print(f"导演: {response.director}")
print(f"演员列表: {response.cast}")
print(f"评分: {response.rating}")
```

运行结果：

```
电影名: 盗梦空间
上映年份: 2010
导演: 克里斯托弗·诺兰
演员列表: [Actor(name='莱昂纳多·迪卡普里奥', role='多姆·科布'), Actor(name='约瑟夫·高登-莱维特', role='亚瑟'), Actor(name='艾略特·佩吉', role='阿德里安'), Actor(name='汤姆·哈迪', role='伊姆斯'), Actor(name='渡边谦', role='齐藤'), Actor(name='玛丽昂·歌迪亚', role='梅尔'), Actor(name='基里安·墨菲', role='罗伯特·费舍尔'), Actor(name='迈克尔·凯恩', role='迈尔斯')]
评分: 8.8
```

::: info 说明
LLM 能力有限，过于复杂的嵌套结构容易出错，建议：

- 嵌套层级 ≤ 3 层（例如 User → Company → Address → Country 这类 4 层以上深层嵌套就容易漏填或结构出错）；
- 使用清晰的 `description`；
- 必要时拆分成多个独立调用。
:::

**举例 3（多维度评论分析）：**

```python title = "01.Pydantic格式的使用.ipynb"
class Aspect(BaseModel):
    """评论维度"""
    name: str = Field(description="维度名称，如：质量、价格、服务")
    score: int = Field(description="评分，1-5")
    comment: str = Field(description="具体评价")

class ProductReview(BaseModel):
    """产品评论分析"""
    overall_sentiment: str = Field(description="整体情感：positive/negative/neutral")
    overall_score: int = Field(description="综合评分，1-5")
    aspects: list[Aspect] = Field(description="各维度评价")
    summary: str = Field(description="一句话总结")

# 创建结构化模型
structured_model = model.with_structured_output(ProductReview)

# 测试
review_text = """
这款笔记本电脑性能非常强大，运行大型软件毫无压力。
屏幕色彩鲜艳，看视频很舒服。
不过价格有点贵，而且风扇噪音较大。
客服态度很好，物流也快。
总体来说还是值得购买的。
"""

result = structured_model.invoke(
    f"分析以下产品评论：\n{review_text}"
)

print(f"整体情感: {result.overall_sentiment}")
print(f"综合评分: {result.overall_score}/5")
print(f"\n各维度评价:")
for aspect in result.aspects:
    print(f"  - {aspect.name}: {aspect.score}/5 - {aspect.comment}")
print(f"\n总结: {result.summary}")
```

运行结果：

```
整体情感: positive
综合评分: 4/5

各维度评价:
  - 性能: 5/5 - 性能非常强大，运行大型软件毫无压力
  - 屏幕: 5/5 - 色彩鲜艳，看视频很舒服
  - 价格: 2/5 - 价格有点贵，性价比一般
  - 散热/噪音: 2/5 - 风扇噪音较大，影响使用体验
  - 客服: 5/5 - 客服态度很好
  - 物流: 5/5 - 物流速度快

总结: 整体表现优秀、服务体验好，但价格偏高且风扇噪音较大，整体仍值得购买。
```

#### 1.2.6 限制条件

可以通过 `Field()` 的 `min_length`、`max_length`、`gt`、`ge`、`le` 等参数对字符串长度和数值范围进行约束。

**举例 1（Pydantic 本地校验）：**

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import BaseModel, Field, ValidationError

class User(BaseModel):
    name: str = Field(description="姓名", min_length=2, max_length=50)
    age: int = Field(description="年龄", le=150)
    email: str = Field(description="邮箱")

try:
    user1 = User(name="tom", age=20, email="tom@126.com")
    print(f"[OK] {user1}")
except ValidationError as e:
    print(f"[FAIL] {e}")
```

运行结果：

```
[OK] name='tom' age=20 email='tom@126.com'
```

```python title = "01.Pydantic格式的使用.ipynb"
from pydantic import ValidationError

try:
    user2 = User(name="tom", age=200, email="tom@126.com")
    print(f"[OK] {user2}")
except ValidationError as e:
    print(f"[FAIL] {e}")
```

运行结果：

```
[FAIL] 1 validation error for User
age
  Input should be less than or equal to 150 [type=less_than_equal, input_value=200, input_type=int]
    For further information visit https://errors.pydantic.dev/2.12/v/less_than_equal
```

**举例 2（结合大模型约束）：**

```python title = "01.Pydantic格式的使用.ipynb"
class Product(BaseModel):
    """产品信息（严格验证）"""
    name: str = Field(description="产品名称（字符串类型）", min_length=2)
    price: float = Field(description="价格，数字类型", gt=0)
    stock: int = Field(description="库存，整数类型", ge=0)

structured_model = model.with_structured_output(Product)
result = structured_model.invoke("华为mate 80 promax 价格是7999，当前库存100")
print(result)
```

运行结果：

```
name='华为mate 80 promax' price=7999.0 stock=100
```

```python title = "01.Pydantic格式的使用.ipynb"
result = structured_model.invoke("华为mate 80 promax 价格是-7999，当前库存-100")
print(result)
```

运行结果：

```
None
```

由于 `gt=0`、`ge=0` 约束会被写入传给模型的 JSON Schema，当用户输入本身为负数（与正数约束冲突）时，`deepseek-flash` 无法同时忠实提取又满足范围要求，因此 `with_structured_output()` 解析返回了 `None`（不同模型表现有所差异，部分模型可能会自行改写为正数）。

### 1.3 工作流程图解

整个 Pydantic 结构化输出从模型定义到返回对象的完整流转过程如下：

![LangChain Pydantic 结构化输出工作流程](/assets/image/code/python/langchain/structured-output/pydantic-structured-output-flow.png)

**第 1 步：定义结构**

先通过继承 `BaseModel` 定义目标数据结构与字段说明，例如：

```python
from pydantic import BaseModel, Field

class BookInfo(BaseModel):
    title: str = Field(description="书名")
    author: str = Field(description="作者名字")
    tags: list[str] = Field(description="书籍的标签或分类")
```

**第 2 步：协议转换**

LangChain 内部会调用 Pydantic 的底层方法（如 `model_json_schema()`），将上述 Python 类**自动转换为标准的 JSON Schema**。该 Schema 详细描述了字段名称、字段类型（如 `string`、`array` 等）以及字段说明（`description`）。

**第 3 步：模型交互与强约束**

LangChain 会将转换后的 JSON Schema 包装进发送给大模型的 API 请求中：

- **调用方式（`with_structured_output()`）**：主流大模型（如 OpenAI、DeepSeek、Anthropic、Gemini 等）普遍支持函数/工具调用（Function/Tool Calling）或 JSON Mode / JSON Schema 模式，LangChain 会把 Schema 作为工具定义或结构约束一并传入；
- **模型侧约束**：当底层启用如 `strict=True` 等严格结构化输出参数时，模型会启动**语法采样约束（Grammar-based sampling）**——在解码生成每个 token 时严格沿着 JSON Schema 语法树采样，从底层保证输出格式不走样。

**第 4 步：自动解析与验证**

当大模型返回符合 JSON 规范的字符串或工具调用参数后，LangChain 内部对应的 Pydantic 解析器（按 `method` 分别使用 `PydanticToolsParser`、`PydanticOutputParser` 或内置 JSON Schema 解析器）会接管后续处理：

1. **解析（Parsing）**：将模型返回的 JSON 字符串解析为 Python 字典；
2. **验证（Validation）**：将字典传入你定义的 Pydantic 模型类中，由 Pydantic 自动校验字段是否缺失、数据类型及范围约束是否满足（若校验失败则会抛出 `ValidationError`，或交由上游重试逻辑处理）；
3. **返回（Return）**：校验通过后，最终拿到的不再是原始字符串，而是一个**可直接通过点号访问属性的 Python Pydantic 对象**（例如 `result.title`）。

## 2.TypedDict

### 2.1 什么是 TypedDict

`TypedDict` 是 Python 3.8+ 引入的一种类型提示工具，**即带有类型声明的字典结构**，适合需要快速定义字典结构且无需 Pydantic 重量级功能的场景。

1. 普通 `dict` 没有类型信息：

```
{
    "title": "盗梦空间",
    "year": 2010,
    "director": "克里斯托弗·诺兰",
    "rating": 9.3
}
```

2. `TypedDict` 可以进一步说明：

   - 这个字典应该有哪些字段；
   - 每个字段的类型是什么。

但需要注意：`TypedDict` 主要是**静态类型声明**，而不是运行时强校验器。

```python title = "02.TypedDict格式的使用.ipynb"
from typing_extensions import TypedDict

class MovieDict(TypedDict):
    title: str
    year: int
    director: str
    rating: float

movie: MovieDict = {
    "title1": "盗梦空间",
    "year": 2010,
    "director": "克里斯托弗·诺兰",
    "rating": 8.8,
}

print(movie)
```

当实例化字典的键名与 `TypedDict` 定义不一致时，IDE 的静态类型检查会标出提示：

![TypedDict 字段名不匹配时 IDE 的静态类型检查提示](/assets/image/code/python/langchain/structured-output/typeddict-field-mismatch.png)

但不会在运行时抛出异常，输出如下所示：

```
{
 'title1': '盗梦空间',
 'year': 2010,
 'director': '克里斯托弗·诺兰',
 'rating': 8.8
}
```

### 2.2 基本使用

**`Annotated` 的使用**

`Annotated` 用来在“类型”之外再附加一些额外信息，即**元数据**，类似于 Pydantic 的 `Field`。

**基本形式：**

```
Annotated[类型, 附加信息1, 附加信息2, ...]
```

以下示例继续复用篇首已初始化好的 `model`：

**举例 1（返回简单结构）：**

```python title = "02.TypedDict格式的使用.ipynb"
from typing_extensions import TypedDict, Annotated

class MovieTypedDict(TypedDict):
    """电影的信息"""
    title: Annotated[str, "电影的名称"]
    year: Annotated[int, "电影的上映时间，四位数"]
    director: Annotated[str, "电影的导演"]
    rating: Annotated[float, "电影的评分，满分是10分，可以包含一位小数"]

structured_model = model.with_structured_output(MovieTypedDict)
response = structured_model.invoke("给我介绍一下电影《星际穿越》")
print(response)
print(type(response))
```

运行结果：

```
{'title': '星际穿越', 'year': 2014, 'director': '克里斯托弗·诺兰', 'rating': 9.4}
<class 'dict'>
```

**举例 2（返回嵌套结构）：**

```python title = "02.TypedDict格式的使用.ipynb"
class Actor(TypedDict):
    """演员的信息"""
    name: Annotated[str, "演员的名字"]
    role: Annotated[str, "演员的角色"]

class MovieTypedDict(TypedDict):
    """电影的信息"""
    title: Annotated[str, "电影的名称"]
    year: Annotated[int, "电影的上映时间，四位数"]
    director: Annotated[str, "电影的导演"]
    rating: Annotated[float, "电影的评分，满分是10分，可以包含一位小数"]
    # 嵌套列表结构
    cast: Annotated[list[Actor], "演员的列表"]

structured_model = model.with_structured_output(MovieTypedDict)
response = structured_model.invoke("给我介绍一下电影《星际穿越》")
print(response)
print(type(response))
```

运行结果：

```
{'title': '星际穿越', 'year': 2014, 'director': '克里斯托弗·诺兰', 'rating': 9.4, 'cast': [{'name': '马修·麦康纳', 'role': '库珀（Cooper）'}, {'name': '安妮·海瑟薇', 'role': '布兰德（Brand）'}, {'name': '杰西卡·查斯坦', 'role': '成年墨菲（Murph）'}, {'name': '迈克尔·凯恩', 'role': '布兰德教授'}, {'name': '马特·达蒙', 'role': '曼恩博士'}, {'name': '麦肯基·弗依', 'role': '少年墨菲'}]}
<class 'dict'>
```

**举例 3（`...` 的使用）：**

`...` 是 Python 的字面量，等价于 `Ellipsis`，可以理解为占位符。下游框架（如 LangChain）可以对 `...` 作定制化处理，例如 LangChain 中 `Annotated` 的 `...` 表示当前字段是必须存在的，不可省略，用来指示模型的输出。

```python title = "02.TypedDict格式的使用.ipynb"
class MovieDict(TypedDict):
    """电影的信息"""
    title: Annotated[str, ..., "电影的名称"]
    year: Annotated[int, ..., "电影的上映时间，四位数"]
    director: Annotated[str, ..., "电影的导演"]
    rating: Annotated[float, ..., "电影的评分，满分是10分，可以包含一位小数"]

structured_model = model.with_structured_output(MovieDict)
response = structured_model.invoke("根据这段话抽取盗梦空间的信息，不包含的信息可以留空：盗梦空间在2010年上映，导演是克里斯托弗·诺兰。")
print(response)
```

运行结果：

```
None
```

由于 4 个字段均通过 `...` 标记为必填，而提示词要求“不包含的信息可以留空”，`deepseek-flash` 在无法同时满足必填约束与不编造要求时，解析返回了 `None`（不同模型表现有所不同，部分模型可能会填入 `0` 或空字符串 `""`；若去掉 `rating` 中的 `...` 使其变为可选，即可正常返回包含其余三个字段的字典）。

## 3.JSON Schema

这种方式需要按照 [JSON Schema 规范](https://json-schema.org/understanding-json-schema/about) 手动编写字典结构，比较繁琐，并且缺少运行时校验机制，实际开发中不推荐。

**举例 1（返回简单结构）：**

```python title = "03.JSON Schema格式的使用.ipynb"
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

structured_model = model.with_structured_output(json_schema, method="json_schema")
response = structured_model.invoke("给我盗梦空间的信息")
print(response)
print(type(response))
```

运行结果：

```
{'title': '盗梦空间', 'year': 2010, 'director': '克里斯托弗·诺兰', 'rating': 8.8}
<class 'dict'>
```

::: info 说明
1. **`method`**：指定结构化输出的实现方式（如 `"function_calling"`、`"json_mode"`、`"json_schema"`，其中 `"json_schema"` 表示调用模型供应商提供的专用结构化输出接口），是否真正支持取决于模型供应商及 LangChain 适配器的实现。例如，DeepSeek 官方服务原生不支持 `json_schema` 模式，但 `langchain-deepseek` 适配器会在检测到 `method="json_schema"` 时自动回退为 `"function_calling"`，因此上面代码依然可以正常运行。
2. 定义 `json_schema` 时指定的 `title`、`description`、`type`、`properties`、`required` 是遵循 JSON Schema 规范的标准关键字，几个关键字说明如下：
   - `title`：为整个 Schema 或特定属性提供可读标题；顶层 `title` 在 `function_calling` 模式下会被当作工具函数名使用，因此需使用英文标识符（不能包含中文或空格）。
   - `description`：提供更详细的文字描述，说明 Schema 或属性的用途，和 `title` 一样旨在帮助模型理解。
   - `type`：定义当前数据节点的数据类型，常见类型有 `string`、`number`、`integer`、`boolean`、`object`、`array`、`null`，其中 `object` 即表示 JSON 对象。
   - `properties`：用于定义 JSON 对象（`object`）中可以包含哪些属性（键），以及每个属性对应的值类型和说明。
   - `required`：当 `type` 为 `"object"` 时使用，是一个数组，列出对象中必须存在的属性名。
:::

**举例 2（返回嵌套结构）：**

```python title = "03.JSON Schema格式的使用.ipynb"
# 1. 定义嵌套的 JSON Schema
project_schema = {
    "title": "MovieInfo",
    "description": "包含电影标题、上映年份、导演、演员和评分的电影对象",
    "type": "object",
    "properties": {
        "title": {"type": "string", "description": "电影标题"},
        "year": {"type": "integer", "description": "上映年份"},
        "director": {"type": "string", "description": "导演"},
        "cast": {  # 定义嵌套数组
            "type": "array",
            "description": "演员列表",
            "items": {
                "type": "object",
                "properties": {
                    "name": {"type": "string", "description": "演员姓名"},
                    "role": {"type": "string", "description": "演员角色"}
                },
                "required": ["name", "role"]
            }
        },
        "rating": {"type": "number", "description": "评分（10分制）"}
    },
    "required": ["title", "year", "director", "cast", "rating"]
}

structured_model = model.with_structured_output(project_schema, method="json_schema")
response = structured_model.invoke("生成一个关于《星际穿越》的电影信息，包含导演、演员、评分")
print(response)
```

运行结果：

```
{'title': '星际穿越', 'year': 2014, 'director': '克里斯托弗·诺兰', 'cast': [{'name': '马修·麦康纳', 'role': '约瑟夫·库珀'}, {'name': '安妮·海瑟薇', 'role': '阿米莉亚·布兰德'}, {'name': '杰西卡·查斯坦', 'role': '墨菲·库珀'}, {'name': '迈克尔·凯恩', 'role': '布兰德教授'}, {'name': '麦肯吉·弗依', 'role': '幼年墨菲'}], 'rating': 9.4}
```

## 4.@dataclass

`@dataclass` 是 Python 标准库 `dataclasses` 提供的类装饰器，用于简化“以字段为核心”的数据类定义。

给类加上 `@dataclass` 后，Python 会根据字段声明自动生成常用方法，例如：

- `__init__`
- `__repr__`
- `__eq__`

因此，从**对象行为**上看，使用 `@dataclass` 创建的类常常近似于手写这些方法的普通类：

```python
from dataclasses import dataclass

@dataclass
class Movie:
    title: str
    year: int
    director: str
    rating: float
```

这类写法的主要价值是让“数据结构定义”更简洁、更清晰。

::: warning 注意
虽然 `@dataclass` 在行为上接近于手写 `__init__`、`__repr__`、`__eq__` 的普通类，但二者**并不完全等价**。`@dataclass` 修饰后的类仍然是普通的 Python 类，但它会被标准库标记为**数据类**并携带 `dataclass` 的字段元信息；手写 `__init__` 等方法的普通类不能替代 `@dataclass` 修饰的类——前者可以作为 LangChain 的 Schema，而后者不行。
:::

在 `@dataclass` 中同样可以搭配 `pydantic.Field(description=...)` 为字段补充描述信息，帮助模型准确理解字段含义：

```python title = "04.@dataclass的使用.ipynb"
from dataclasses import dataclass
from pydantic import Field

@dataclass
class Movie:
    """
    电影的详细信息
    """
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
{'title': '盗梦空间', 'year': 2010, 'director': '克里斯托弗·诺兰', 'rating': 9.4}
<class 'dict'>
```

`@dataclass` 作为 Schema，返回的是**未经校验的字典**。

::: tip 本节小结
- 以上四种模式中，**只有 `Pydantic` 返回 Schema 类实例并会在运行时校验字段与类型**；`TypedDict`、`JSON Schema` 与 `@dataclass` 默认都返回普通 `dict`，且不进行运行时强校验。
- 关于这四种模式在字段不匹配时的具体校验差异，以及 `with_structured_output()` 的进阶用法，将在下一节《类型校验与获取方式》中进一步验证。
:::
