
# 2.1 智能体概述

智能体是一个能够感知环境并在环境中自主行动以实现特定目标的系统。它具有以下几个关键特征：
1. 自主性 - 智能体可以在没有直接人为干预的情况下运作，能够自行决策和行动。
2. 响应性 - 能够感知环境并对环境变化做出及时响应。
3. 主动性 - 不仅被动响应环境,还可以主动采取行动来实现目标。
4. 社交能力 - 能够与其他智能体或人类进行交互和协作。

从应用角度，智能体可以分为几类：
1. 任务型智能体 - 专注于完成特定任务,如虚拟助手、智能客服等
2. 学习型智能体 - 通过与环境交互不断学习和改进,如强化学习智能体
3. 协作型智能体 - 多个智能体协同工作,形成多智能体系统
4. 对话型智能体 - 专门用于自然语言交互的智能体,如我这样的语言模型

在实现方面，现代智能体通常基于以下技术：
- 大语言模型(LLM)作为认知和决策的核心
- 规划系统用于制定行动计划
- 记忆系统存储相关信息和经验
- 工具使用能力来扩展行动范围
# 2.2 Agent 设计原则与方法


## 2.2.1 智能体包含三个核心部分
1. 感知模块
2. 决策模块
3. 执行模块





# 2.3 Model

## 2.3.1. 支持的模型

https://fmhw1n4zpn.feishu.cn/docx/AF4XdOZpIo6TOaxzDK8cxInNnCe#share-SuUOdEh28or0FSxKovmcVbLsnGh

ModelFactory create 方法创建
model_platform 
model_type
model_config_dict



ModelPlatformType
参考 API 文档
https://docs.camel-ai.org/camel.types.html#camel.types.enums.ModelPlatformType

ModelType
参考 API 文档
https://docs.camel-ai.org/camel.types.html#camel.types.ModelType

ModelConfigDict
参考 API 文档
https://docs.camel-ai.org/camel.configs.html#




## 2.3.2 通过 API 调用模型

在.env 文件中添加
ZHIPUAI_API_KEY=你的 zhipu api key
ZHIPUAI_API_BASE_URL=https://open.bigmodel.cn/api/paas/v4/

按照教材，添加 load_dotenv，api 调用 zhipu GLM4

```Python
import os

from camel.agents import ChatAgent
from camel.configs import ZhipuAIConfig
from camel.messages import BaseMessage
from camel.models import ModelFactory
from camel.types import ModelPlatformType, ModelType

from dotenv import load_dotenv
import os
load_dotenv()

model = ModelFactory.create(
    model_platform=ModelPlatformType.ZHIPU,
    model_type=ModelType.GLM_4,
    model_config_dict=ZhipuAIConfig(temperature=0.2).as_dict(),
    api_key=os.environ.get("ZHIPUAI_API_KEY"),
    url=os.environ.get("ZHIPUAI_API_BASE_URL"),
)

# 设置system prompt
sys_msg = BaseMessage.make_assistant_message(
    role_name="Assistant",
    content="You are a helpful assistant.",
)

# 初始化agent
camel_agent = ChatAgent(system_message=sys_msg, model=model, output_language="zh")#这里同样可以设置输出语言

user_msg = BaseMessage.make_user_message(
    role_name="User",
    content="""Say hi to CAMEL AI, one open-source community 
    dedicated to the study of autonomous and communicative agents.""",
)


# 调用模型
response = camel_agent.step(user_msg)
print(response.msgs[0].content)

#以下是模型回复的内容
#'''
#===============================================================================
#你好，向CAMEL AI这个致力于自主交互式智能体研究的开源社区问好。
#===============================================================================
```

![[Pasted image 20250215194805.png]]

如果您想使用与 OpenAI 的 API 兼容的接口（即遵循 OpenAI 提供的 API 规范和认证方式），可以将model替换为以下代码：
这个例子是 zhipu 的
model_type 是相同的，model_platform和 model_config_dict 是不太一致的。
```python
import os

from camel.agents import ChatAgent
from camel.configs import ZhipuAIConfig
from camel.messages import BaseMessage
from camel.models import ModelFactory
from camel.types import ModelPlatformType, ModelType

from dotenv import load_dotenv
import os
load_dotenv()

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type=ModelType.GLM_4,
	model_config_dict={"temperature":0.4,"max_tokens":4096},
	api_key=os.environ.get("ZHIPUAI_API_KEY"),
	url=os.environ.get("ZHIPUAI_API_BASE_URL"),
)

# 设置system prompt
sys_msg = BaseMessage.make_assistant_message(
	role_name="Assistant",
	content="You are a helpful assistant.",
)

  
# 初始化agent

camel_agent = ChatAgent(system_message=sys_msg, model=model, output_language="zh")#这里同样可以设置输出语言


user_msg = BaseMessage.make_user_message(
	role_name="User",
	content="""Say hi to CAMEL AI, one open-source community
	dedicated to the study of autonomous and communicative agents.""",
)

# 调用模型
response = camel_agent.step(user_msg)
print(response.msgs[0].content)
```


![[Pasted image 20250215212141.png]]
## 2.3.3 使用开源模型

### 2.3.3.1 使用 ollama

Ollama 是一个开源的机器学习框架，专注于让用户轻松地创建和使用各种语言模型。它提供了一个简单的 API，能够将预训练的语言模型（例如 GPT 系列）集成到你的应用程序中。Ollama 支持许多主流的机器学习模型和任务，如文本生成、对话系统、文本分类等。通过它的简单接口，开发者能够方便地进行模型加载、推理以及与模型交互。

我本机环境有限，所以没有选教材中的 7b，选了一个 1.5b 的, 在项目目录中创建 ModelFile
```text
FROM qwen2.5:1.5b

# set the temperature to 1 [higher is more creative, lower is more coherent]
PARAMETER temperature 1

# set the system message
SYSTEM """
"""
```

```bash
ollama create camel-qwen2.5 -f ./Modelfile
```

![[Pasted image 20250215222013.png]]

注意：model_type 要和 ollama create 命令中 llm 的 name 保持一致

```python
import os

from camel.agents import ChatAgent
from camel.configs import ZhipuAIConfig
from camel.messages import BaseMessage
from camel.models import ModelFactory
from camel.types import ModelPlatformType, ModelType

# ollama qwen2.5 1.5b
model = ModelFactory.create(
	model_platform=ModelPlatformType.OLLAMA,
	model_type="camel-qwen2.5",
	model_config_dict={"temperature":0.4,"max_tokens":4096},
)

# 设置system prompt
sys_msg = BaseMessage.make_assistant_message(
	role_name="Assistant",
	content="You are a helpful assistant.",
)

# 初始化agent
camel_agent = ChatAgent(system_message=sys_msg, model=model, output_language="zh")#这里同样可以设置输出语言

user_msg = BaseMessage.make_user_message(
	role_name="User",
	content="""Say hi to CAMEL AI, one open-source community
	dedicated to the study of autonomous and communicative agents.""",
)

# 调用模型
response = camel_agent.step(user_msg)
print(response.msgs[0].content)
```


![[Pasted image 20250215222539.png]]



### 2.3.3.2 使用 vLLM

备注：因本地环境没有 GPU ，等下周有环境了，测试下这段代码。
vLLM 是一个高效的、面向大规模语言模型的推理库，专为大规模语言模型设计，旨在提高推理速度和减少资源消耗。vLLM 的一个核心特性是它能够在多种硬件环境下（例如单 GPU、多 GPU，甚至 CPU）高效运行，极大地降低了推理成本。

1. 首先安装[vLLM](https://docs.vllm.ai/en/latest/getting_started/installation.html)
2. 设置 vLLM 后，启动兼容 OpenAI 的服务器，例如：

```Python
python -m vllm.entrypoints.openai.api_server --model microsoft/Phi-3-mini-4k-instruct --api-key vllm --dtype bfloat16
```

之后同样使用以下代码替换model：`model`

```Python
vllm_model = ModelFactory.create(
    model_platform=ModelPlatformType.VLLM,
    model_type="microsoft/Phi-3-mini-4k-instruct",
    url="http://localhost:8000/v1", # 可选
    model_config_dict={"temperature": 0.4}, #可选
    )
```


# 2.4 Messages

## 2.4.1 概述

Agent 代理者：可以是一个执行指令的智能程序或系统
Message 信息：可以是传递的指令、问题或数据

BaseMessage 是所有消息对象的基础类，为对话中每一个消息提供统一的结构和标准化的处理方式



## 2.4.2 创建和使用 Messages

### 2.4.2.1 创建BaseMessage实例的最小化是示例

```python
from camel.messages import BaseMessage
from camel.types import RoleType

# 创建一个简单的用户消息
message = BaseMessage(
    role_name="example_user",
    role_type=RoleType.USER,
    content="Hello, CAMEL!",
    meta_dict={} #添加必需的meta dict参数，即使为空也要提供，否则会报 TypeError
)

print(message)

#输出
#>>>
#BaseMessage(role_name='example_user', role_type=<RoleType.USER: 'user'>, #meta_dict={}, content='Hello, CAMEL!', video_bytes=None, image_list=None, #image_detail='auto', video_detail='low', parsed=None)
```
**关键属性介绍**
- `role_name`：给消息一个容易辨识的名称，如 `"User"`、`"Assistant"` 或 `"System"`。在更复杂的场景中，你或许会有多个用户、多个 Agent，通过 `role_name` 能帮助你追踪消息来源。
- `role_type`：角色类型一般来自 `RoleType` 枚举，以明确此消息在对话中的身份。例如：
    - `RoleType.USER`：表示该消息来自用户
    - `RoleType.ASSISTANT`：表示该消息来自智能助手
- `content`：消息的核心载体，一般是文本，也可能是解析指令、问题描述或描述性文字

![[Pasted image 20250215224223.png]]

### 2.4.2.2  添加多模态的 BaseMessage

除了纯文本外，`BaseMessage` 还支持包含图片、视频等多模态信息。这可以为你的对话系统带来更丰富的交互体验。下面的示例展示了如何向 `BaseMessage` 添加一张图片。假设你已将一张图片加载为 `PIL.Image` 对象：

注：教程中缺少了 BaseMessage 和 RoleType 的 import 语句

```python
from PIL import Image
from io import BytesIO
import requests
from camel.messages import BaseMessage
from camel.types import RoleType

# 下载一张图片并创建一个 PIL Image 对象
url = "https://raw.githubusercontent.com/camel-ai/camel/master/misc/logo_light.png"

response = requests.get(url)
img = Image.open(BytesIO(response.content))

# 创建包含图片的用户消息
image_message = BaseMessage(
	role_name="User_with_image",
	role_type=RoleType.USER,
	content="Here is an image",
	meta_dict={},
	image_list=[img] # 将图片列表作为参数传入
)

print(image_message)

#>>> BaseMessage(role_name='User_with_image', role_type=<RoleType.USER: 'user'>, meta_dict={}, content='Here is an image', video_bytes=None, image_list=[<PIL.PngImagePlugin.PngImageFile image mode=RGBA size=3520x720 at 0x1DDFF8E88F0>], image_detail='auto', video_detail='low', parsed=None)
```

![[Pasted image 20250215225009.png]]

## 2.4.3 不同类型的消息的处理

### 2.4.3.1 快速生成不同类型的消息

通过 `BaseMessage` 的类方法，可以快捷创建出用户（User）、助手（Assistant）的消息：

```Python
from camel.messages import BaseMessage

# 创建用户消息
user_msg = BaseMessage.make_user_message(
    role_name="User_1",
    content="Hi, what can you do?"
)

# 创建助手消息
assistant_msg = BaseMessage.make_assistant_message(
    role_name="Assistant_1",
    content="I can help you with various tasks."
)

print("User Message:", user_msg)
print("Assistant Message:", assistant_msg)
```

在上述示例中，你无需再手动指定 `role_type`，使用这些类方法即可轻松创建特定角色的消息。这样有助于在你的应用中保持代码整洁和可读性。

### 2.4.3.2 更新消息内容

当需要基于某条原有的消息创建略有改动的新消息。`BaseMessage` 提供了 `create_new_instance()` 方法，使你能在保持原消息基础信息的同时，轻松更新 `content`：

```Python
# 基于用户消息创建一个新消息，内容稍作修改
updated_user_msg = user_msg.create_new_instance("Hi, can you tell me more about CAMEL?")
print("Updated User Message:", updated_user_msg)
```

这个方法非常有用，可以在对话过程中根据上下文动态构建消息流，而无需从头创建所有参数。

### 2.4.3.3 将消息转换为字典格式
当需要查看消息内部结构，或者将消息数据传给其它系统、序列化保存，`BaseMessage` 的 `to_dict()` 方法可以直接将消息对象转化为字典结构：

```Python
msg_dict = assistant_msg.to_dict()
print("Message as dict:", msg_dict)
```

输出的字典中会包含消息的 `role_name`、`role_type`、`content` 等信息，可以轻松与其它数据处理流程对接。

### 2.4.3.4 适配 OpenAI 后端的消息格式
当需要将消息传给 OpenAI 的对话接口。`BaseMessage` 提供了一组方法来将现有消息快速转化成符合 OpenAI 后端需求的格式。例如：

```Python
from camel.types import OpenAIBackendRole

# 将用户消息转化为OpenAI后端兼容的用户消息
openai_user_msg = user_msg.to_openai_message(role_at_backend=OpenAIBackendRole.USER)
print("OpenAI-compatible user message:", openai_user_msg)

# 将助手消息转化为OpenAI后端的助手消息
openai_assistant_msg = assistant_msg.to_openai_assistant_message()
print("OpenAI-compatible assistant message:", openai_assistant_msg)
```

通过这些方法，可以轻松地将 `BaseMessage` 对象接入到 OpenAI 接口的调用流程中，无需手动编写繁琐的转换逻辑。


上述代码
```python
from camel.messages import BaseMessage

# 创建用户消息
user_msg = BaseMessage.make_user_message(
	role_name="User_1",
	content="Hi, what can you do?"
)

# 创建助手消息
assistant_msg = BaseMessage.make_assistant_message(
	role_name="Assistant_1",
	content="I can help you with various tasks."
)

print("User Message:", user_msg)
print("Assistant Message:", assistant_msg)

updated_user_msg = user_msg.create_new_instance("Hi, can you tell me more about CAMEL?")
print("Updated User Message:", updated_user_msg)

msg_dict = assistant_msg.to_dict()
print("Message as dict:", msg_dict)

from camel.types import OpenAIBackendRole
# 将用户消息转化为OpenAI后端兼容的用户消息
openai_user_msg = user_msg.to_openai_message(role_at_backend=OpenAIBackendRole.USER)
print("OpenAI-compatible user message:", openai_user_msg)

# 将助手消息转化为OpenAI后端的助手消息
openai_assistant_msg = assistant_msg.to_openai_assistant_message()
print("OpenAI-compatible assistant message:", openai_assistant_msg)
```

运行情况
![[Pasted image 20250215232329.png]]

## 2.4.4 与ChatAgent协作

`ChatAgent` 是 CAMEL 系统中负责对话处理与智能回应的组件。当你将 `BaseMessage` 对象传递给 `ChatAgent` 时，`ChatAgent` 将根据系统和用户消息的内容，生成具有上下文感知的回复。

### 2.4.4.1 将文本消息直接交给 ChatAgent 的基本用法

如果仅想与智能助手进行一段简单的对话，可以直接构造一个文本类型的用户消息，并使用 `ChatAgent` 的 `step()` 方法进行响应，在实际使用过程中，我们无需严格按照BaseMessage的格式来设置我们的message，`ChatAgent`会通过make_assistant_message等方法会将字符串格式的msg转换成BaseMessage，我们只需要用最简便的字符串来设置我们message，当然，如果你对role_name和role_type有特殊要求的话，也可以按照BaseMessage的格式来设置message：

```Python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
    model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
    model_type="Qwen/Qwen2.5-72B-Instruct",
    url='https://api-inference.modelscope.cn/v1/',
    api_key=api_key
)

# 创建系统消息，告诉ChatAgent自己的角色定位
system_msg = "You are a helpful assistant that responds to user queries."

# 实例化一个ChatAgent
chat_agent = ChatAgent(model=model, system_message=system_msg,output_language='zh')

# 构造用户消息
user_msg = "Hello! Can you tell me something about CAMEL AI?"

# 将用户消息传给ChatAgent，并获取回复
response = chat_agent.step(user_msg)
print("Assistant Response:", response.msgs[0].content)

#>>>
#Assistant Response: 当然可以！CAMEL AI 是一个先进的语言模型，它被设计用来进行多轮对话、理解复杂指令并生成高质量的文本。这个模型能够处理各种任务，比如回答问题、撰写文章、创作故事等。CAMEL AI 的目标是通过自然语言处理技术，为用户提供更加智能和人性化的交互体验。如果你有任何具体的问题或需要帮助的地方，欢迎随时告诉我！
```

![[Pasted image 20250216002957.png]]

### 2.4.4.2 使用 BaseMessage传递更丰富的上下文和多模态消息给 ChatAgent

`BaseMessage` 不仅可用于传递纯文本，还可扩展为多模态消息。当你在对话中加入图片、视频或自定义元数据时，`ChatAgent` 有机会根据这些额外信息提供更有针对性的回答。例如，在发送消息时，你可以在 `BaseMessage` 中包含图片列表或自定义的 `meta_dict` 信息，帮助 `ChatAgent` 理解上下文或额外提示：
  
```Python
# 在用户消息中添加元数据
user_msg_with_meta = BaseMessage.make_user_message(
    role_name="User",
    content="Here is some extra context in the metadata.",
    meta_dict={"context_info": "User is interested in AI frameworks."}
)

response_with_meta = chat_agent.step(user_msg_with_meta)
print("Assistant Response with metadata:", response_with_meta.msgs[0].content)
```

在此示例中，元数据 `context_info` 可用于在更复杂的逻辑中帮助 `ChatAgent` 推断用户意图或提供更有针对性的回答。

![[Pasted image 20250216005549.png]]

### 2.4.4.3 实际案例：发送图片并获得智能回复

演示一个更完整的用例：发送一张图片给 `ChatAgent`，让它根据图片内容进行描述或回答相关问题。这可以用于场景如：让智能助手识别图像中的物体、提取图像信息，或者对图片进行描述。

```python
from camel.agents import ChatAgent
from camel.messages import BaseMessage
from camel.models import ModelFactory
from camel.types import ModelPlatformType,RoleType

from io import BytesIO
import requests
from PIL import Image
import os

from dotenv import load_dotenv
load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/QVQ-72B-Preview",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key,
	model_config_dict={"temperature":0.4,"max_tokens":4096},
)

# 实例化ChatAgent
chat_agent = ChatAgent(model=model,output_language='中文')

# 图片URL
url = "https://img0.baidu.com/it/u=2205376118,3235587920&fm=253&fmt=auto&app=120&f=JPEG?w=846&h=800"
response = requests.get(url)
img = Image.open(BytesIO(response.content))

user_image_msg = BaseMessage.make_user_message(
	role_name="User",
	content="请描述这张图片的内容",
	image_list=[img] # 将图片放入列表中
)

# 将包含图片的消息传给ChatAgent
response_with_image = chat_agent.step(user_image_msg)
print("Assistant's description of the image:", response_with_image.msgs[0].content)
```

![[Pasted image 20250216010103.png]]


## 2.4.5 Response
Agent（Agent）在与用户交互的过程中，会根据用户的输入生成相应的响应。这些响应不仅包含要显示给用户的消息，还可能包含额外的信息，如会话状态、上下文数据等。`camel.responses` 模块是 CAMEL 框架中处理聊天Agent响应的重要部分。其中`ChatAgentResponse` 类用于封装聊天Agent（`ChatAgent`）的交互输出，结构化响应内容，便于开发者访问消息、会话状态等信息。

一个典型的Agent响应通常包括以下几个部分：
- **消息内容（Message Content）**：这是用户直接看到的部分，如文本、图片等。
- **会话状态（Session Status）**：指示会话是否继续、结束或需要进行其他操作。
- **附加信息（Additional Information）**：用于存储上下文数据、调试信息或其他辅助数据。

`ChatAgentResponse` 的类属性包括：
- `msgs`：一个包含 `BaseMessage` 对象的列表，表示Agent生成的消息。根据模式的不同，列表内容会有所不同：
    - 空列表：表示消息生成时出现错误。
    - 单条消息：表示正常的消息生成操作。
    - 多条消息：表示Agent处于“批评者模式”（critic mode）。
- `terminated`：一个布尔值，指示聊天会话是否已经被Agent终止。
- `info`：一个字典，包含与会话相关的附加信息，例如使用统计或工具调用信息。

```python
from camel.responses import ChatAgentResponse
from camel.messages import BaseMessage
from camel.types import RoleType

# 创建一个 ChatAgentResponse 实例
response = ChatAgentResponse(
	msgs=[
		BaseMessage(
		role_name="Assistant", # 助手的角色名称
		role_type=RoleType.ASSISTANT, # 指定角色类型
		content="你好，我可以帮您做什么？", # 消息内容
		meta_dict={} # 提供一个空的元数据字典（可根据需要填充）
		)
	],
	terminated=False, # 会话未终止
	info={"usage": {"prompt_tokens": 10, "completion_tokens": 15}} # 附加信息
)

# 访问属性
messages = response.msgs # 获取Agent生成的消息
is_terminated = response.terminated # 会话是否终止
additional_info = response.info # 获取附加信息

# 打印消息内容
print("消息内容:", messages[0].content)
# 打印会话是否终止
print("会话是否终止:", is_terminated)
# 打印附加信息
print("附加信息:", additional_info)
```
原教程在“消息内容：”冒号不是 utf 的英文字符，报错。小坑，记得避。

![[Pasted image 20250216010708.png]]
`camel.responses` 包为Agent的响应提供了一个结构化和规范化的方式。通过使用 `ChatAgentResponse` 类，开发者可以确保所有响应都符合预期的格式，并且易于扩展和维护。

## 2.4.6 实践练习

#### 2.4.6.1 扩展消息属性
要求：创建一个用户消息，并在 `meta_dict` 中增加若干条元数据（如用户偏好、语言设置等）。将该消息传递给 `ChatAgent`，观察系统在回答中是否有所变化。
练习：

```python 

```

#### 2.4.6.2 多轮对话场景
要求：使用 `BaseMessage` 连续发送多条用户消息，模拟多轮对话。比如，先询问 CAMEL 的用途，然后再根据回复提出后续问题，看看 `ChatAgent` 是否能保持上下文连贯。
练习：

#### 2.4.6.3 多模态信息尝试
要求：尝试传入不同图片或使用 `image_detail` 等参数，观察 `ChatAgent` 的回答变化。可以试试让 `ChatAgent` 对比两张不同的图片，并描述区别。
练习：

#### 2.4.6.4 与OpenAI 接口整合
要求：将生成的 `BaseMessage` 转为 OpenAI 后端可用的消息格式，然后使用 OpenAI 的 ChatCompletion 接口来获取答案。比较一下与 `ChatAgent` 内部实现的响应有何不同。
练习：


# 2.5 Prompt Engineering

## 2.5.1 概述

提示词工程(Prompt Engineering)
给 AI 下指令，通过不改变模型的内部参数或权重来引导大语言模型（LLM）生成预期的结果。

## 2.5.2 怎么写好提示词

1. 明确表达需求
2. 提出任务
3. 描述细节
4. 更准确的描述细节
5. 复杂任务的指导
6. 给出清洗的界限
7. 举例子

## 2.5.3 上下文学习（ICL）

> 参考Stanford的[Blog1](https://ai.stanford.edu/blog/in-context-learning/),[Blog2](https://ai.stanford.edu/blog/understanding-incontext/)

### 2.5.3.1 什么是 ICL
上下文学习（In-Context Learning）指的是通过提供几个任务示例/说明，让预训练模型理解任务本身。模型无需进行fine-tuning，只需通过几个示例输入和输出对，就能为新输入生成正确的输出。


### 2.5.3.2 ICL的发展历程

### 2.5.3.3 ICL 

### 2.5.3.2 ICL 基础原理

ICL可以分为以下三种类型：
1. **Few-shot Learning**：提供多个示例。例如：“将中文翻译为英文。你好->hello，再见->goodbye，购买->purchase，销售->”，模型应预测下一个输出为“sell”。
2. **One-shot Learning**：提供一个示例。例如：“将中文翻译为英文。你好->hello，销售->”，模型应预测下一个输出为“sell”。
3. **Zero-shot Learning**：无示例。例如：“将中文翻译为英文。销售->”，模型应预测下一个输出为“sell”。
它的主要流程包括以下几个步骤：
1. 预训练
2. 演示设计
3. 推理阶段
4. 训练阶段
5. 推理阶段




上下文学习（In-Context Learning，ICL）是GPT-3首次提出的一种特殊prompt形式，它已经成为利用大型语言模型（LLMs）的典型方法之一。


## 2.5.4 思维链（CoT）

CoT是一种改进的Prompt策略，旨在提升LLM在复杂推理任务中的表现。


标准提示（Standard Prompting）
	1. **Zero-Shot-CoT**：没有提供具体的例子，只是在问题中加一句“让我们一步步思考”（Let's think step by step）。这种简单的提示就能“唤醒” AI 的推理能力。
	2.  **Few-Shot-CoT**：给 AI 一些例子，每个例子都包含问题、推理过程和答案，像是给 AI 讲解解题步骤。通过这些例子，AI 就能模仿这些推理步骤解决新问题。


思维链提示（Chain-of-Thought Prompting）

为什么 CoT 有效？

我们理解 CoT：
- **模型规模要足够大**：如果 AI 太小（比如理解力不足），思维链可能就不起作用，因为它连基础知识都还不理解。
- **任务不能太简单**：对于一些非常简单的问题，思维链没有太大帮助，因为 AI 已经能直接给出答案。
- **训练数据的联系**：如果 AI 在训练中学到的数据彼此联系紧密，思维链的效果会更好。
- **示例中的错误**：有趣的是，即使给 AI 的示例中有些错误步骤，思维链依然有效。这说明 CoT 更像是在“指挥” AI 去做一步步的推理，而不是教 AI 具体怎么做。

简而言之，思维链的效果，可能在于它强迫 AI 按步骤思考，就像老师要求学生把解题过程写下来一样，不仅是为了得到答案，更是为了更好地理解问题的过程。

## 2.5.5 Camel 中的 prompt


```python
from camel.agents import TaskSpecifyAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType, TaskType
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
    model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
    model_type="Qwen/Qwen2.5-72B-Instruct",
    url='https://api-inference.modelscope.cn/v1/',
    api_key=api_key
)
task_specify_agent = TaskSpecifyAgent(
    model=model, task_type=TaskType.AI_SOCIETY,output_language='中文'
)
specified_task_prompt = task_specify_agent.run(
    task_prompt="Improving stage presence and performance skills",
    meta_dict=dict(
        assistant_role="Musician", user_role="Student", word_limit=100
    ),
)
print(f"Specified task prompt:\n{specified_task_prompt}\n")

#>>>
#Specified task prompt:
#Musician will coach Student on dynamic stage movement, audience engagement #techniques, and emotional expression during performances, enhancing overall #charisma and connection with the audience.
```

## 2.6 Memory

## 2.6.1 简介

在Agent系统中，Memory模块是一个关键的组件，其主要功能是存储和检索信息，以支持agent的学习和决策过程。该模块模拟人类记忆的某些特征，能够动态地保存和更新信息，使agent能够利用过去的经验进行推理和决策。

**为什么要有Memory模块？**

试想一下，当你和agent交互时，如果agent没有记忆，那就没法进行多轮对话了。你每次提问都相当于重新开始一个对话，对话就不具备连续性。

Memory模块通常包括以下几个核心功能：
1. **信息储存**：能够高效存储多种形式的数据，包括事实、事件、规则和上下文信息，以便在需要时快速访问。
2. **信息检索**：支持根据特定查询或上下文快速检索相关信息，帮助agent在需要时做出准确的判断。
3. **记忆更新**：能够根据新的信息和经验动态更新存储内容，以反映环境或任务的变化。
4. **记忆管理**：包括老化机制和优先级管理，确保较重要的信息能够长期保留，而不再需要的信息可以被有效清除，以优化存储资源的使用。

CAMEL 中的Memory模块提供了一个灵活的系统，用于存储、检索和管理 Agent的信息。它使Agent能够在对话中维护上下文，并从过去的交互中检索相关信息，从而提高 AI 响应的连贯性和相关性。

## 2.6.2 ChatHistoryBlock

ChatHistoryBlock 是一个基于键值存储的聊天历史记忆块实现。

- 使用键值存储后端(BaseKeyValueStorage)
- 支持窗口式检索
- 实现消息权重衰减机制
      **初始化参数**
- `storage`: 存储后端,默认使用`InMemoryKeyValueStorage`
- `keep_rate`: 历史消息权重衰减率,默认 0.9
      该模块主要实现了以下方法：
- `retrieve()`：使用可选的窗口大小获取最近的聊天记录
- `write_records()`：将新记录写入聊天记录
- `clear()`：删除所有聊天消息

## 2.6.3 VectorDBBlock

`VectorDBBlock` 是一个基于向量数据库的语义记忆块实现。有关向量的部分可以参考[第五章](https://fmhw1n4zpn.feishu.cn/docx/AF4XdOZpIo6TOaxzDK8cxInNnCe#share-EufWdDs8soIeExxL39jcOdcBnzg)。
- 使用向量存储后端（`BaseVectorStorage`）
- 支持语义相似度检索
- 实现消息的向量化存储

**初始化参数**
- `storage`：可选 BaseVectorStorage （默认：`QdrantStorage`)
- `embedding`：可选 BaseEmbedding（默认值：`OpenAIEmbedding`)

该模块主要实现了以下方法：
- `retrieve()`：根据关键字获取相似记录
- `write_records()`：将新记录转换并写入矢量数据库
- `clear()`：从向量数据库中删除所有记录

该模块的工作流程如下：
1. 存储过程:
    1. 将消息内容转换为向量表示
    2. 生成唯一标识符（UUID）
    3. 将向量和原始消息存入向量数据库
        
2. 检索过程:
    1. 将查询关键词转换为向量
    2. 在向量空间中搜索相似向量
    3. 返回相似度最高的记录

# 2.7 Tools
## 2.7.1 工具说明

**工具：**工具类似于 OpenAI Functions。在 CAMEL，我们提供了各种常用工具，您可以直接使用。虽然内置工具可能非常有用，但您很可能需要定义自己的工具。下文会说明如何创建自定义工具。
工具本质上是一个具有名称、描述、输入参数和输出类型的函数

**工具包：**工具包是旨在良好协同工作的工具集合。

## 2.7.2 动手实践

# 2.8 作业

## 2.8.1 task1

### 2.8.1.1 健康顾问 Agent

1. **角色扮演任务****Agent**：使用 `AISocietyPromptTemplateDict`，创建一个角色扮演任务Agent。假设你想让 AI 扮演一个“健康顾问”，为一个“患者”提供饮食和锻炼建议。请用思维链方式分解整个建议过程，逐步提供健康方案。

```python
from camel.agents import TaskSpecifyAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType, TaskType
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key
)

task_specify_agent = TaskSpecifyAgent(
	model=model, task_type=TaskType.AI_SOCIETY,output_language='中文'
)

specified_task_prompt = task_specify_agent.run(
	task_prompt="为一个35岁的上班族，长期久坐，体重超标，希望改善健康状况的患者提供饮食和运动建议",
	meta_dict=dict(
		assistant_role="健康顾问", user_role="患者", word_limit=100
	),

)

print(f"Specified task prompt:\n{specified_task_prompt}\n")
```

![[Pasted image 20250216021710.png]]
