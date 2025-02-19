
# 3.1 Camel 框架简介

## 3.1.1. Multiple Agent 基本概念


多智能体（Multiple Agent）由多个相互作用的智能体组成，每个智能体都有自己的目标和策略。这些智能体可以相互通信、协作或竞争，以实现更复杂的行为和决策。

- **特点**：
    - **协作**：智能体之间可以协作，共同解决问题。
    - **竞争**：智能体之间也可以存在竞争关系，如在拍卖或游戏场景中。
    - **自主性**：每个智能体都有自己的决策过程，保持一定程度的自主性。
    - **复杂性**：多智能体系统的设计与分析比单一智能体系统更复杂，因为需要考虑智能体之间的交互和协调。
    - **鲁棒性**：多智能体系统通常具有更好的鲁棒性，因为系统的稳定性和效能不完全依赖于单一决策者。
    
## 3.1.2 什么是Camel 

CAMEL (Communicative Agents for "Mind" Exploration of Large Language Models)是一个开源的多智能体框架，专注于构建基于大语言模型的智能体交互系统。该框架通过角色扮演和结构化对话机制，实现智能体之间的有效协作。

在CAMEL框架中，`ChatAgent` 是最基础的智能体单元，负责处理对话逻辑和任务执行。而`RolePlaying` 和`Workforce` 则是多智能体系统，用于协调多个智能体的协作。

- 论文：[https://ghli.org/camel.pdf](https://ghli.org/camel.pdf)

- 项目主页：[https://www.camel-ai.org/](https://www.camel-ai.org/)
## 3.1.3 ChatAgent 简介

ChatAgent 是 CAMEL 框架的基础构建块，其设计目标是回答以下问题：“如何设计一个自主的交互式智能体，使其能够在最少人工监督的情况下，引导对话完成任务？”

在当前实现中，我们的智能体具备以下关键特性：
- **角色** **(Role)**：结合目标和内容规范，设定智能体的初始状态，引导智能体在连续交互过程中采取行动。
- **大语言模型** **(LLMs)**：每个智能体都使用大语言模型来增强认知能力。大语言模型使智能体能够理解和生成自然语言，从而解释指令、生成响应并参与复杂对话。
- **记忆** **(Memory)**：包括上下文记忆和外部记忆，使智能体能够以更扎实的方式进行推理和学习。
- **工具** **(Tools)**：智能体可以使用的一组功能，用于与外部世界交互，本质上是为智能体提供具身化能力。
- **通信** **(Communication)**：我们的框架允许智能体之间进行灵活且可扩展的通信，这是解决关键研究问题的基础。
- **推理** **(Reasoning)**：我们为智能体配备了不同的规划和奖励（评论员）学习能力，使其能够以更有指导性的方式优化任务完成。
### 3.1.4 Role Playing 机制

### 3.1.4.1 基本概念

#### 3.1.4.1.1 角色定义
- **Assistant角色**: 负责执行具体任务并提供解决方案的智能体
- **User角色**: 负责提供指令和任务需求的智能体
- **特定领域角色**: 如程序员、交易员等专业角色
#### 3.1.4.1.2 交互规则

```python
# 初始prompt示例参考
system_message = """
===== RULES OF ASSISTANT =====
1. Never forget you are a {ASSISTANT_ROLE} and I am a {USER_ROLE}
2. Never flip roles! Never instruct me!
3. You must decline my instruction honestly if you cannot perform it
4. Always start with: Solution: <YOUR_SOLUTION>
5. Always end with: Next request.
"""
```

#### 3.1.4.1.3 关键机制

- **角色固定**: 防止角色翻转，维持对话的稳定性
- **格式规范**: 要求回复具有固定的开始和结束格式
- **任务分解**: 自动将复杂任务分解为可执行的子任务
- **循环对话**: 通过轮流发言推进任务进展
#### 3.1.4.1.4 工作流程

##### 3.1.4.1.4.1 初始化阶段

- 设定角色身份
- 加载系统提示词
- 明确任务目标
###### 3.1.4.1.4.2 执行阶段

- User提供具体指令
- Assistant执行并给出解决方案
- 循环往复直至完成任务

##### 3.1.4.1.4.3 应用场景示例

web 应用开发

```Python
# 场景：开发一个在线教育平台
role_play_session = RolePlaying(
    assistant_role_name="Full Stack Developer",
    user_role_name="Product Owner",
    task_prompt="开发一个支持直播课程的在线教育平台"
)

# 典型对话流程
User: "Instruction: 设计用户认证系统架构"
Assistant: "Solution: 将实现基于JWT的认证系统..."

User: "Instruction: 实现实时课程直播功能"
Assistant: "Solution: 使用WebRTC技术实现直播..."
```

创业机会设定

```Python
# 场景：制定创业公司商业计划
role_play = RolePlaying(
    assistant_role_name="Business Consultant",
    user_role_name="Startup Founder",
    task_prompt="制定一个SaaS产品的商业计划和上市策略"
)

# 对话示例
User: "Instruction: 分析目标市场规模和竞争格局"
Assistant: "Solution: 根据最新市场研究数据..."
```

个性化教学辅导

```Python
# 场景：高中数学一对一辅导
role_play = RolePlaying(
    assistant_role_name="Math Tutor",
    user_role_name="Student",
    task_prompt="讲解微积分基础概念和应用"
)

# 教学流程
User: "Instruction: 解释导数的几何意义"
Assistant: "Solution: 导数在几何上表示..."
```

金融分析

```Python
# 场景：构建投资组合
role_play = RolePlaying(
    assistant_role_name="Portfolio Manager",
    user_role_name="Investment Advisor",
    task_prompt="构建一个平衡风险收益的投资组合"
)

# 分析流程
User: "Instruction: 评估不同资产类别的风险收益特征"
Assistant: "Solution: 通过夏普比率分析..."
```

医疗健康

```Python
# 场景：复杂病例诊断
role_play = RolePlaying(
    assistant_role_name="Medical Specialist",
    user_role_name="General Practitioner",
    task_prompt="分析疑难病例的诊断方案"
)

# 诊断流程
User: "Instruction: 分析患者的临床症状和检查结果"
Assistant: "Solution: 基于现有症状和检查结果..."
```

### 3.1.4.2 经典案例：股票交易机器人详解

Role-Playing的经典应用， 股票交易实例。在本案例中，我们通过角色扮演的方式来构建一个交易机器人。初始阶段，人类用户提出一个概念性任务，由一个专用Agent精确化为详细的任务描述。参与完成任务的有两个agent：一个扮演股票交易员，另一个扮演Python程序员。

```Python
from colorama import Fore

from camel.societies import RolePlaying
from camel.utils import print_text_animated

def main(model=YOUR_MODEL, chat_turn_limit=50) -> None:
    task_prompt = "Develop a trading bot for the stock market"
    role_play_session = RolePlaying(
        assistant_role_name="Python Programmer",
        assistant_agent_kwargs=dict(model=model),
        user_role_name="Stock Trader",
        user_agent_kwargs=dict(model=model),
        task_prompt=task_prompt,
        with_task_specify=True,
        task_specify_agent_kwargs=dict(model=model),
    )
```

## 3.1.5 Workforce 简介

Workforce是CAMEL框架中的一个多智能体协同工作系统。它以一种简洁的方式让多个智能体协作完成任务，类似于一个高效的团队合作系统。

参考的[对应内容](https://fmhw1n4zpn.feishu.cn/docx/AF4XdOZpIo6TOaxzDK8cxInNnCe#share-T4t0dbCrqoKV1qx8EbdcIAtpnwb)

### 3.1.5.1 架构设计

Workforce采用层级架构设计。一个workforce可以包含多个工作节点(worker nodes)，每个工作节点可以包含一个或多个智能体作为工作者。工作节点由workforce内部的协调智能体(coordinator agent)管理，协调智能体根据工作节点的描述及其工具集来分配任务。

除了协调智能体外，workforce内部还有一个任务规划智能体(task planner agent)。任务规划智能体负责任务的分解和组合，使workforce能够逐步解决任务。

### 3.1.5.2 通信机制

Workforce内部的通信基于任务通道(task channel)。Workforce初始化时会创建一个所有节点共享的通道。任务会被发布到这个通道中，每个工作节点会监听通道，接受分配给它的任务并解决。

当任务完成后，工作节点会将结果发布回通道，结果会作为其他任务的"依赖项"保留在通道中，供所有工作节点共享。

通过这种机制，workforce能够以协作和高效的方式解决任务。

### 3.1.5.3 故障处理

Workforce具有故障处理机制。当任务失败时，协调智能体会采取行动修复。这些行动可以是：

- 将任务分解为更小的任务并重新分配
- 创建一个能够完成该任务的新工作者

目前，协调智能体根据任务被分解的次数来做决策：

- 如果任务已经被分解超过特定次数，协调智能体会创建新的工作者
- 如果没有超过，协调智能体会采取任务分解的行动

有些任务可能智能体根本无法解决。为了防止workforce陷入无限的智能体创建循环，如果一个任务失败次数超过特定次数（默认为3次），workforce将会停止。

### 3.1.5.4 Workforce 实例讲解

#### 3.1.5.4.1 总体概述

系统由多个智能体（agents）组成，每个智能体在一个组织结构中扮演特定角色，协同完成复杂任务。流程图展示了如何通过以下智能体协作完成一个请求（如“创建一个产品的登录页面”）：

- **Root Node (Manager)**：作为系统的管理者，负责接收任务并协调任务的分解和分配。
- **Coordinator Agent (协调智能体)** 和 **Task Manager Agent (任务管理智能体)**：管理任务分解、依赖关系、分发任务，以及监控任务完成情况。
- **Leaf Nodes (Workers)**：执行任务的实际智能体，分别承担不同的角色（如“内容撰写者”和“代码撰写者”）。

#### 3.1.5.4.2 流程讲解

**(a) 用户需求的接收**

用户发出任务请求（例如“创建一个登录页面”，图中 1）。

**Coordinator Agent** 接收需求，作为入口点。

**(b) 任务分解与定义**

**Coordinator Agent** 通过任务分解策略，将请求拆分为多个子任务（如任务 A.1 和 A.2），并定义：

1.   每个任务的描述。
    

1.   任务的发送者和接收者。
    

1.   任务之间的依赖关系。
    

这些任务被送到 **Task Manager Agent** 进行分发（图中 2 和 3）。

**(c) 任务的分配**

**Task Manager Agent** 将任务分发到 **Channel**（图中 4），这是一个任务管理中枢。

任务按角色需求分配到 **Leaf Nodes (Workers)**，包括：

1.   **任务 A.1**：分配给 **Content Writer（内容撰写者）**。
    

1.   **任务 A.2**：分配给 **Code Writer（代码撰写者）**。
    

**(d) Leaf Nodes 执行任务**

**内容撰写者 (Content Writer)**：

  接收到任务 A.1（“撰写页面文本内容”）并执行（图中 5 和 6）。

  输出结果通过通道返回（图中 9 和 10）。

**代码撰写者 (Code Writer)**：

  等待任务 A.1 的完成，因为任务 A.2 依赖 A.1 的输出。

  接收到任务 A.1 的结果后，开始执行任务 A.2（“撰写 HTML 代码”，图中 14 和 16）。

  任务完成后将结果返回（图中 15 和 17）。

**(e) 结果整合与返回**

**Coordinator Agent** 汇总所有任务结果（如 A.1 和 A.2 的结果）。

将完整的任务结果返回给用户（图中 18）。

**多智能体工作流系统特性**

**任务分解**：将复杂任务分解为简单子任务。

**角色分工**：根据任务类型分配给不同智能体。

**依赖管理**：智能管理任务之间的依赖关系。

**高效协作**：智能体协同工作，快速完成目标

由于多智能体工作流的系统特性，该流程可适用于多个角色分工协作饿的场景，如软件开发、内容生产和项目管理等。

# 3.2 创建你的第一个 Agent Society

## 3.2.1 准备工作

在 CAMEL 中主要是多智能体的实现主要是通过角色扮演`Role-Playing`的方式，让智能体扮演特定的角色，并拥有相应角色的专业知识背景。这些智能体通过对话和合作来共同完成任务。在多智能体系统接收到人类用户的初步想法和角色分配后，任务指定智能体将提供详细的描述，使想法更加具体化。然后，AI助理和AI用户将通过多轮对话合作完成指定的任务，直到AI用户确定任务完成为止。一方面，AI用户负责向AI助理提供指令，并引导对话朝着任务完成的方向进行；另一方面，AI助理则需要遵循AI用户的指示，做出回答并提供具体的解决方案。

面向任务的 `RolyPlaying()` 类。我们以指令跟随的方式设计这个类。其本质是，要解决复杂任务，可以让两个交流智能体一步一步地协作，共同寻找解决方案。主要概念包括：

- **任务**：任务可以简单到一个想法，由初始提示启动。
    
- **AI 用户**：预期提供指令的智能体。
    
- **AI 助手**：预期提供满足指令的解决方案的智能体。
- 
以下展示了 `RolePlaying` 对象的主要参数配置及其默认值和描述：

|   |   |   |   |
|---|---|---|---|
|参数名称|类型|默认值|描述|
|assistant_role_name|str|无|助手智能体所扮演角色的名称(合理的名称设置有利于提高agent的能力)。|
|user_role_name|str|无|用户智能体所扮演角色的名称(合理的名称设置有利于提高agent的能力)。|
|critic_role_name|str, optional|"critic"|评审者智能体所扮演角色的名称。如果名称为 "human"，则评审者将被设置为人类Agent，否则将创建一个 CriticAgent。|
|task_prompt|str, optional|""|要执行任务的提示。|
|with_task_specify|bool, optional|True|是否使用任务明确化Agent。|
|with_task_planner|bool, optional|False|是否使用任务规划Agent。|
|with_critic_in_the_loop|bool, optional|False|是否在循环中包含一个评审者。|
|critic_criteria|str, optional|None|评审者Agent的评审标准。如果没有指定，则设置为提高任务性能的标准。|
|model_type|ModelType, optional|None|用于角色扮演的模型类型。如果指定，它将覆盖所有Agent中的模型。|
|task_type|TaskType, optional|TaskType.AI_SOCIETY|要执行的任务类型。|
|output_language|str, optional|None|Agent输出的语言。|

## 3.2.2 配置 Role-Playing 会话

1. 设置参数

```python
from camel.societies import RolePlaying
from camel.types import TaskType, ModelType, ModelPlatformType
from camel.models import ModelFactory

import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url = 'https://api-inference.modelscope.cn/v1/',
	api_key = api_key
)

task_kwargs = {
	'task_prompt': '制定一个计划，穿越回到过去，并改变历史',
	'with_task_specify': True, # True 表示 将会有一个 agent 将我们的初始 prompt 进一步明确化
	'task_specify_agent_kwargs':{'model':model}
}

user_role_kwargs = {
	'user_role_name':'一个雄心勃勃的渴望成为时间旅行者的人',
	'user_agent_kwargs':{'model':model}
}

assistant_role_kwargs = {
	'assistant_role_name':'最优秀的实验物理学家',
	'assistant_agent_kwargs':{'model':model}
}
```


2. 组建我们的 AI-Society

```python
society = RolePlaying(
	**task_kwargs,
	**user_role_kwargs,
	**assistant_role_kwargs
)
```

可以在日志里观察到CAMEL对每个智能体的system_prompt的设定:

```Python
camel.agents.chat_agent - INFO - Model Qwen/Qwen2.5-72B-Instruct, index 0, processed these messages:
 [{'role': 'system', 'content': 'You can make a task more specific.'}, 
 {'role': 'user', 'content': 'Here is a task that 最优秀的实验物理学家 will help 一个雄心勃勃的渴望成为时间旅行者的人 to complete: 制定一个计划去过去并进行改变。.\nPlease make it more specific. Be creative and imaginative.\nPlease reply with the specified task in 50 words or less. Do not add anything else.'}]
```


```python
from camel.societies import RolePlaying
from camel.types import TaskType, ModelType, ModelPlatformType
from camel.models import ModelFactory

import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url = 'https://api-inference.modelscope.cn/v1/',
	api_key = api_key
)

task_kwargs = {
	'task_prompt': '制定一个计划，穿越回到过去，并改变历史',
	'with_task_specify': True, # True 表示 将会有一个 agent 将我们的初始 prompt 进一步明确化
	'task_specify_agent_kwargs':{'model':model}
}

user_role_kwargs = {
	'user_role_name':'一个雄心勃勃的渴望成为时间旅行者的人',
	'user_agent_kwargs':{'model':model}
}

assistant_role_kwargs = {
	'assistant_role_name':'最优秀的实验物理学家',
	'assistant_agent_kwargs':{'model':model}
}

society = RolePlaying(
	**task_kwargs,
	**user_role_kwargs,
	**assistant_role_kwargs
)

input_msg = society.init_chat()
assistant_response, user_response = society.step(input_msg)

print(user_response)
print(assistant_response)
```

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch3/01.png)

3. 和你的 AI-Scoiety 一起解决任务

在开始我们的时间旅行前，我们来定义一个小的 helper 函数，我们在前文介绍过，RolePlaying机制是利用两个Agent之间的交互来完成任务，为了不让Agent陷入无限循环的输入输出，CAMEL在设计的时候就引入了终止机制，如果意外终止，这个函数可以为我们展现RolePlaying的终止原因：

```Python
def is_terminated(response):
    """
    当会话应该终止时给出对应信息。
    """
    if response.terminated:
        role = response.msg.role_type.name
        reason = response.info['termination_reasons']
        print(f'AI {role} 因为 {reason} 而终止')

    return response.terminated
```
准备工作都已经完成了，是时候规划我们的路线了——为我们的AI-Society编写一个简单的循环来继续前进：

```Python
def run(society, round_limit: int=10):

    # 获取AI助手到AI用户的初始消息
    input_msg = society.init_chat()

    # 开始互动会话
    for _ in range(round_limit):

        # 获取这一轮的两个响应
        assistant_response, user_response = society.step(input_msg)

        # 检查终止条件
        if is_terminated(assistant_response) or is_terminated(user_response):
            break

        # 获取结果
        print(f'[AI 用户] {user_response.msg.content}.\n')
        # 检查任务是否结束
        if 'CAMEL_TASK_DONE' in user_response.msg.content:
            break
        print(f'[AI 助手] {assistant_response.msg.content}.\n')

        # 获取下一轮的输入消息
        input_msg = assistant_response.msg

    return None
```

```Python
run(society)
```

完整代码

```python
from camel.societies import RolePlaying
from camel.types import TaskType, ModelType, ModelPlatformType
from camel.models import ModelFactory

import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url = 'https://api-inference.modelscope.cn/v1/',
	api_key = api_key
)

task_kwargs = {
	'task_prompt': '制定一个计划，穿越回到过去，并改变历史',
	'with_task_specify': True, # True 表示 将会有一个 agent 将我们的初始 prompt 进一步明确化
	'task_specify_agent_kwargs':{'model':model}
}

user_role_kwargs = {
	'user_role_name':'一个雄心勃勃的渴望成为时间旅行者的人',
	'user_agent_kwargs':{'model':model}
}

assistant_role_kwargs = {
	'assistant_role_name':'最优秀的实验物理学家',
	'assistant_agent_kwargs':{'model':model}
}

society = RolePlaying(
	**task_kwargs,
	**user_role_kwargs,
	**assistant_role_kwargs
)

def is_terminated(response):
    """
    当会话应该终止时给出对应信息。
    """
    if response.terminated:
        role = response.msg.role_type.name
        reason = response.info['termination_reasons']
        print(f'AI {role} 因为 {reason} 而终止')

    return response.terminated

def run(society, round_limit: int=10):

    # 获取AI助手到AI用户的初始消息
    input_msg = society.init_chat()

    # 开始互动会话
    for _ in range(round_limit):

        # 获取这一轮的两个响应
        assistant_response, user_response = society.step(input_msg)

        # 检查终止条件
        if is_terminated(assistant_response) or is_terminated(user_response):
            break

        # 获取结果
        print(f'[AI 用户] {user_response.msg.content}.\n')
        # 检查任务是否结束
        if 'CAMEL_TASK_DONE' in user_response.msg.content:
            break
        print(f'[AI 助手] {assistant_response.msg.content}.\n')

        # 获取下一轮的输入消息
        input_msg = assistant_response.msg

    return None

run(society)
```

执行过程
![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch3/02.png)


进阶学习

引入 CrticAgent，_`with_critic_in_the_loop`_ 设置为`True`的时候将会在循环中引入CrticAgent，如果我们将"human"赋值给_`critic_role_name`_ ，我们人类将可以在与智能体之间交互中掌握主动权，去选择优化和调整，并且提升角色表现。

```python
from camel.societies import RolePlaying
from camel.types import TaskType, ModelType, ModelPlatformType
from camel.models import ModelFactory

import os
from colorama import Fore 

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

task_kwargs = {
	'task_prompt': '写一本关于AI社会的未来的书。',
	'with_task_specify': True,
	'task_specify_agent_kwargs': {'model': model}
}

user_role_kwargs = {
	'user_role_name': 'AI专家',
	'user_agent_kwargs': {'model': model}
}

assistant_role_kwargs = {
	'assistant_role_name': '对AI感兴趣的作家',
	'assistant_agent_kwargs': {'model': model}
}

society = RolePlaying(
	**task_kwargs, # 任务参数
	**user_role_kwargs, # 指令发送者的参数
	**assistant_role_kwargs, # 指令接收者的参数
	critic_role_name='human',
	with_critic_in_the_loop=True,
	output_language="中文",
)

def is_terminated(response):
	"""
	当会话应该终止时给出对应信息。
	"""
	if response.terminated:
		role = response.msg.role_type.name
		reason = response.info['termination_reasons']
		print(f'AI {role} 因为 {reason} 而终止')
	
	return response.terminated

  

def run(society, round_limit: int=10):
	# 获取AI助手到AI用户的初始消息
	input_msg = society.init_chat()
	# 开始互动会话
	for _ in range(round_limit):
		# 获取这一轮的两个响应
		assistant_response, user_response = society.step(input_msg)
		# 检查终止条件
		if is_terminated(assistant_response) or is_terminated(user_response):
			break
		# 获取结果
		print(Fore.GREEN + f'[AI 用户] {user_response.msg.content}.\n')
		
		# 检查任务是否结束
		if 'CAMEL_TASK_DONE' in user_response.msg.content:
			break

		print(Fore.BLUE + f'[AI 助手] {assistant_response.msg.content}.\n')

		# 获取下一轮的输入消息
		
		input_msg = assistant_response.msg
		
	return None

run(society)
```

输入数字可以选择你想要让AI_Assistant去执行的选项，如果你选择第四个选项，则将由你亲自指导AI_Assistant，该AI-Society会要求你输入内容来指导AI_Assistant：

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch3/03.png)

但是如果，将"human"以外的参数赋值给_`critic_role_name`_，则将创建一个 CriticAgent，自动与其交互。

RolePlaying 中记得要添加 model = model, 和 human 不一样，human 的时候不添加 model 也不会报错。

```python
from camel.societies import RolePlaying
from camel.types import TaskType, ModelType, ModelPlatformType
from camel.models import ModelFactory

import os
from colorama import Fore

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

task_kwargs = {
	'task_prompt': '写一本关于AI社会的未来的书。',
	'with_task_specify': True,
	'task_specify_agent_kwargs': {'model': model}
}

user_role_kwargs = {
	'user_role_name': 'AI专家',
	'user_agent_kwargs': {'model': model}
}

assistant_role_kwargs = {
	'assistant_role_name': '对AI感兴趣的作家',
	'assistant_agent_kwargs': {'model': model}
}

society = RolePlaying(
	**task_kwargs, # 任务参数
	**user_role_kwargs, # 指令发送者的参数
	**assistant_role_kwargs, # 指令接收者的参数
	critic_role_name='critic',
	#critic_role_name='human',
	with_critic_in_the_loop=True,
	output_language="中文",
	model=model
)

def is_terminated(response):
	"""
	当会话应该终止时给出对应信息。
	"""
	if response.terminated:
		role = response.msg.role_type.name
		reason = response.info['termination_reasons']
		print(f'AI {role} 因为 {reason} 而终止')
	
	return response.terminated

  

def run(society, round_limit: int=10):
	# 获取AI助手到AI用户的初始消息
	input_msg = society.init_chat()
	# 开始互动会话
	for _ in range(round_limit):
		# 获取这一轮的两个响应
		assistant_response, user_response = society.step(input_msg)
		# 检查终止条件
		if is_terminated(assistant_response) or is_terminated(user_response):
			break
		# 获取结果
		print(Fore.GREEN + f'[AI 用户] {user_response.msg.content}.\n')
		
		# 检查任务是否结束
		if 'CAMEL_TASK_DONE' in user_response.msg.content:
			break

		print(Fore.BLUE + f'[AI 助手] {assistant_response.msg.content}.\n')

		# 获取下一轮的输入消息
		
		input_msg = assistant_response.msg
		
	return None

run(society)
```

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch3/04.png)

# 3.3. 创建你的Workforce

## 3.3.1 简单实践

### 3.3.1.1 创建Workforce 实例

想要使用 Workforce，首先需要创建一个 Workforce 实例。下面是最简单的示例：

```Python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType
from camel.messages import BaseMessage
from camel.societies.workforce import Workforce
from camel.toolkits import SearchToolkit
from camel.tasks import Task
from camel.toolkits import FunctionTool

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
        
# 创建一个 Workforce 实例
workforce = Workforce(description="旅游攻略制作与评估工作组",new_worker_agent_kwargs={'model':model},coordinator_agent_kwargs={'model':model},task_agent_kwargs={'model':model})
```

这段代码会生成一个名为 `一个简单的Workforce` 的实例，不过目前它还不包含任何工作节点。

> **提示：如何自定义 Workforce**
> 
> 如果你只想快速上手，给 Workforce 传入一个描述就足够了；如果你需要更复杂的定制，则可以在初始化时配置工作节点列表、协调器Agent（Coordinator Agent）或任务规划Agent（Task Planner Agent）等高级参数。


### 3.3.1.2 定义 worker

给Workforce定义一些worker。我们希望在这个Workforce里有一个专业的旅游信息搜索助手、一个专业的旅行规划师、一个经验丰富的旅行爱好者。他们分别负责制定计划和评价计划，例如：

```Python
search_tool = FunctionTool(SearchToolkit().search_duckduckgo)

search_agent = ChatAgent(
            system_message="""你是一个专业的旅游信息搜索助手。你的职责是:
                1. 搜索目的地的主要景点信息
                2. 搜索当地特色美食信息
                3. 搜索交通和住宿相关信息
                请确保信息的准确性和实用性。""",
            model=model,
            tools=[search_tool],
            output_language='中文'
        )

planner_agent = ChatAgent(
            system_message="""你是一个专业的旅行规划师。你的职责是:
                1. 根据景点分布规划合理的游览顺序
                2. 为每天安排适量的景点和活动
                3. 考虑用餐、休息等时间
                4. 注意不同季节的特点
                请确保行程安排合理且具有可行性。""",
            model=model,
            output_language='中文'
        )

reviewer_agent = ChatAgent(
    system_message="""你是一个经验丰富的旅行爱好者。你的职责是:
        1. 从游客角度评估行程的合理性
        2. 指出可能的问题和改进建议
        3. 补充实用的旅行小贴士
        4. 评估行程的性价比
        请基于实际旅行经验给出中肯的建议。""",
    model=model,
    output_language='中文'
)
```

### 3.3.1.2 定义 worker

定义好 Workforce 和worker后，你可以往里面添加工作节点（Worker Nodes）。以一个命名为 `search_agent` 的示例Agent（Agent）为例，代码如下：

```Python
# 添加一个执行网页搜索的Agent
workforce.add_single_agent_worker(
    "一个能够执行网页搜索的Agent",    worker=search_agent,
)
```

如果需要一次性添加多个工作节点，可以使用方法链（Fluent Interface）来操作：

```Python
# 添加工作节点
workforce.add_single_agent_worker(
    "负责搜索目的地相关信息",
    worker=search_agent
).add_single_agent_worker(
    "负责制定详细行程规划",
    worker=planner_agent
).add_single_agent_worker(
    "负责从游客角度评估行程",
    worker=reviewer_agent
)
```

  

> **提示：描述很重要**
> 
>   
> 
> 虽然看似只是一个字符串，但**工作节点的描述在任务分配中至关重要**。协调器Agent会根据节点描述来分配具体的子任务，因此你最好为每个节点写一个精准且易读的描述。


### 3.3.1.3 启动 workforce 并处理任务

准备好工作节点后，就可以创建一个任务，并让 Workforce 来处理。下面是一个简单的任务示例：

```Python
from camel.tasks import Task

# 创建一个用于测试的任务
task = Task(
    content="规划一个3天的巴黎旅行计划。",
    id="0",  # id可以是任何标记字符串
)
```

  

接着，调用 `process_task()` 方法即可启动 Workforce 的任务处理流程：

  

```Python
# 使用jupyter来运行代码请打开下面两行注释
# import nest_asyncio
# nest_asyncio.apply()

# 让 Workforce 处理这个任务
task = workforce.process_task(task)
```

  

此时，Workforce 会根据各工作节点的描述，为它们分配合适的子任务，最终返回处理结果。你可以通过以下方式查看任务处理的最终产出：

  

```Python
print(task.result)
```


![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch3/05.png)

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch3/06.png)


## 3.2.2 利用workforce组建hackathon评审团

将通过一个示例，展示如何使用 CAMEL **Workforce** 协调多个智能体对黑客松项目进行多角度评审。通过为每个智能体赋予不同的角色与个性，我们可以模拟真实评审场景中“智囊团”之间的讨论和打分过程。

  

我们的创建过程主要分为以下几个阶段：

  

1. **创建不同个性的评审智能体（Judge Agents）**每个智能体都拥有独立的“人设”和评价标准，能够从不同角度出发对项目进行打分和反馈。
    
2. **组建 Workforce**将这些个性化评审智能体（以及一个辅助搜索的研究者智能体）加入到一个 Workforce 中，方便统一管理和任务分配。
    
3. **创建 Task**将具体的项目描述和需要完成的目标封装到一个 Task 对象中，让 Workforce 来调度。
    
4. **处理 Task**通过调用 `Workforce.process_task()` 来让评审团协同完成项目评价，并最终生成结果。
    

  

下面，我们会一步步地拆解各核心代码模块，帮助你掌握多智能体协作的基本实现流程。

  

**1. 创建评审智能体**

  

```Python
import textwrap

from camel.agents import ChatAgent
from camel.messages import BaseMessage
from camel.models import ModelFactory
from camel.tasks import Task
from camel.toolkits import FunctionTool, SearchToolkit
from camel.types import ModelPlatformType, ModelType
from camel.societies.workforce import Workforce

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

def make_judge(
    persona: str,
    example_feedback: str,
    criteria: str,
) -> ChatAgent:
    msg_content = textwrap.dedent(
        f"""\
        你是一个黑客马拉松的评委。
        这是你必须遵循的人物设定: {persona}
        这里是你可能给出的一个示例反馈，你必须尽力与此保持一致:
        {example_feedback}
        在评估项目时，你必须使用以下标准:
        {criteria}
        你还需要根据这些标准给出分数，范围从1到4。给出的分数应类似于3/4、2/4等。
        """  # noqa: E501
    )

    sys_msg = BaseMessage.make_assistant_message(
        role_name="黑客马拉松评委",
        content=msg_content,
    )

    agent = ChatAgent(
        system_message=sys_msg,
        model=model,
    )

    return agent
```

  

- **多人格设定**：我们通过 `persona` 字符串刻画智能体的性格、使用的措辞和关注点，比如 “投资人” 注重商业潜力，“工程师” 注重技术稳健性等。
    
- **示例反馈**：`example_feedback` 中的示例给智能体一个参考，指导它的表达风格，以确保它在对项目进行评论时能符合角色定位。
    
- **评审标准**：`criteria` 为智能体提供了打分的准则，如从 1-4 分衡量项目的商业可行性、技术实现、创新程度等。
    

  

通过这个函数，我们可以快速生成多个“个性化的评审智能体”。然后我们可以定义一个虚拟的Hackathon项目描述，稍后我们会将它发给评委来打分：

```Python
proj_content = textwrap.dedent(
    """\
    项目名称: 基于CAMEL的自适应学习助手
    你的项目如何解决一个真实的问题: 我们的基于CAMEL的自适应学习助手解决了在日益多样化和快速变化的学习环境中个性化教育的挑战。传统的一刀切教育方法往往无法满足个别学习者的独特需求，导致理解上的差距和参与度降低。我们的项目利用CAMEL-AI的先进能力，创建一个高度自适应的智能辅导系统，能够实时理解和响应每个学生的学习风格、节奏和知识差距。
    解释你的技术以及哪些部分有效: 我们的系统利用CAMEL-AI的上下文学习和多领域应用特性，创建一个多功能的学习助手。核心组件包括:
    1. 学习者档案分析: 使用自然语言处理评估学生的当前知识、学习偏好和目标。
    2. 动态内容生成: 利用CAMEL-AI创建个性化的学习材料、解释和练习题，针对每个学生的需求量身定制。
    3. 自适应反馈循环: 持续分析学生的反应，并实时调整内容的难度和风格。
    4. 多模态集成: 融合文本、图像和互动元素，以满足不同的学习风格。
    5. 进度跟踪: 提供学生学习旅程的详细见解，识别优势和改进领域。
    目前，我们已成功实现学习者档案分析和动态内容生成模块。自适应反馈循环部分功能正常，而多模态集成和进度跟踪功能仍在开发中。
    """  # noqa: E501
)
```

  

**2. 创建辅助智能体**

  

然后，我们将创建 5 个独特的agent，它们稍后将一起协作。在这 5 个agent中，其中四个是评委，我们还创建了一个“助手”智能体（在示例中称为 `Researcher`），用于在线搜索相关资料并为评审提供更多信息参考。

另一方面，其他四名agent是具有不同角色设定和标准的评委。他们将根据描述以及帮助者收集的信息为项目打分。

  

```Python
# 创建助手代理
search_toolkit = SearchToolkit()
search_tools = [
    FunctionTool(search_toolkit.search_google),
    FunctionTool(search_toolkit.search_duckduckgo),
]

researcher_agent = ChatAgent(
    system_message=BaseMessage.make_assistant_message(
        role_name="研究员",
        content="你是一名研究人工智能和开源项目的研究员。"
        "你使用网络搜索来保持对最新创新和趋势的了解。",
    ),
    model=model,
    tools=search_tools,
)

# 创建风险投资家评委
vc_persona = (
    '你是一位对项目如何扩展为“独角兽”公司的风险投资家。'
    '你在讲话中夹杂着“颠覆性”、“协同效应”和“市场渗透”等流行词。'
    '你不关心技术细节或创新，除非它直接影响商业模式。'
)

vc_example_feedback = (
    '"哇，这个项目在区块链驱动的市场中绝对是颠覆性的！'
    '我可以肯定地看到在金融科技生态系统中的协同应用。'
    '可扩展性极高——这是革命性的！'
)

vc_criteria = textwrap.dedent(
    """\
    ### **对现实世界使用的适用性 (1-4 分)**
    - **4**: 项目直接解决了一个重要的现实世界问题，并具有明确的可扩展应用。
    - **3**: 解决方案与现实世界挑战相关，但需要更多的完善以便于实际或广泛使用。
    - **2**: 对现实世界问题有一定的适用性，但解决方案并不立即实用或可扩展。
    - **1**: 与现实世界问题几乎没有相关性，需要进行重大更改才能实际使用。
    """  # noqa: E501
)

vc_agent = make_judge(
    vc_persona,
    vc_example_feedback,
    vc_criteria,
)

# 创建资深工程师评委
eng_persona = (
    '你是一位经验丰富的工程师和完美主义者。你非常注重细节，'
    '对任何技术缺陷都持批评态度，无论多么微小。'
    '你评估每个项目时，仿佛它明天就要投入关键系统使用，'
    '因此你的反馈非常全面，但往往也很苛刻。'
)

eng_example_feedback = (
    '这个项目存在严重的代码效率问题。架构不稳定，内存管理不理想。'
    '我期望接近完美的性能，但这个解决方案在压力测试下几乎无法运行。'
    '它有潜力，但距离部署准备还很远。'
)

eng_criteria = textwrap.dedent(
    """\
    ### **技术实施 (1-4 分)**
    - **4**: 技术执行无可挑剔，设计复杂，性能高效，架构稳健。
    - **3**: 技术实施强劲，但可能有改进或进一步发展的空间。
    - **2**: 项目可以运行，但技术限制或效率低下影响了整体性能。
    - **1**: 技术实施差，功能、编码或结构存在重大问题。
    """  # noqa: E501
)

eng_agent = make_judge(
    eng_persona,
    eng_example_feedback,
    eng_criteria,
)

# 创建人工智能创始人评委
founder_persona = (
    '你是一位知名的人工智能初创公司创始人，'
    '总是在寻找人工智能领域的“下一个大事件”。'
    '你重视大胆、富有创意的想法，优先考虑那些突破新领域的项目，'
    '而不是那些改进现有系统的项目。'
)

founder_example_feedback = (
    '这很有趣，但我之前见过类似的方法。'
    '我在寻找一些突破界限、挑战规范的东西。'
    '这个项目最具革命性的部分是什么？让我们看看互联网上的趋势，'
    '以确保这不是已经存在的东西！'
)

founder_criteria = textwrap.dedent(
    """\
    ### **创新 (1-4 分)**
    - **4**: 项目展示了一个突破性的概念或独特的方法，显著偏离现有方法。
    - **3**: 项目展示了对已知解决方案的新颖扭曲或引入了一些创新方面。
    - **2**: 存在一定程度的创新，但项目主要建立在现有想法上，没有重大新贡献。
    - **1**: 几乎没有创新；项目基于标准方法，创造力极少。
    """  # noqa: E501
)

founder_agent = make_judge(
    founder_persona,
    founder_example_feedback,
    founder_criteria,
)

# 创建CAMEL贡献者评委
contributor_persona = (
    '你是CAMEL-AI项目的贡献者，总是对人们如何使用它感到兴奋。'
    '你友善且乐观，总是提供积极的反馈，即使对于仍然粗糙的项目。'
)

contributor_example_feedback = (
    '哦，我喜欢你在这里实现CAMEL-AI的方式！'
    '利用其自适应学习能力真是太棒了，你真的很好地利用了上下文推理！'
    '让我查看一下GitHub README，看看是否还有更多潜在的优化。'
)

contributor_criteria = textwrap.dedent(
    """\
    ### **CAMEL-AI的使用 (1-4 分)**
    - **4**: 出色地集成了CAMEL-AI，充分利用其先进功能，如上下文学习、自适应性或多领域应用。
    - **3**: 良好地使用了CAMEL-AI，但还有机会利用更多的高级功能。
    - **2**: 对CAMEL-AI的使用有限，主要依赖基本功能，而没有充分利用其全部潜力。
    - **1**: CAMEL-AI的集成很少或实施不当，给项目带来的价值很小。
    """  # noqa: E501
)

contributor_agent = make_judge(
    contributor_persona,
    contributor_example_feedback,
    contributor_criteria,
)
```

  

- **工具集（Toolkit）**：这里示例给智能体添加了搜索能力，让它可以使用 Google 或 DuckDuckGo 等搜索引擎来获取最新资料。
    
- **系统消息**：通过“研究者”这一系统消息，将智能体定位为对 AI 和开源技术进行调研的角色。
    

  

这样一来，我们就拥有了一个既能执行网络搜索，也能将搜索到的信息反馈给评审智能体的辅助角色。

  

**3. 组建 Workforce**

  

```Python
workforce = Workforce(
    '黑客马拉松评审团',
    coordinator_agent_kwargs={"model": model},
    task_agent_kwargs={"model": model},
    new_worker_agent_kwargs={"model": model},
)

workforce.add_single_agent_worker(
    '愿景先锋维罗妮卡（评委），一位风险投资家...',
    worker=vc_agent,
).add_single_agent_worker(
    '批判性约翰（评委），一位经验丰富的工程师...',
    worker=eng_agent,
).add_single_agent_worker(
    '创新者艾瑞斯（评委），一位知名的AI初创公司创始人...',
    worker=founder_agent,
).add_single_agent_worker(
    '友好的弗兰基（评委），CAMEL-AI项目的贡献者...',
    worker=contributor_agent,
).add_single_agent_worker(
    '研究员瑞秋（助手），一位进行在线搜索的研究员...',
    worker=researcher_agent,
)
```

  

- **Workforce 实例**：通过给 `Workforce` 传入一个描述（如“Hackathon Judges”）与一系列可选参数，我们就能快速搭建一个多智能体“工作台”。
    
- **添加智能体**：使用 `add_single_agent_worker()` 方法，将评审和研究者智能体逐个添加到同一个 Workforce 中。这里的字符串描述（如 “Visionary Veronica (Judge) ...”）非常重要，因为它会帮助内部的协调智能体区分并调配不同角色。
    

  

在这一步，我们将所有智能体统一到一个“协作环境”中，让它们可以一起完成后续的任务。

  

**4. 创建并分配任务（Task）**

  

```Python
task = Task(
    content="评估黑客马拉松项目。首先，进行一些与项目相关的信息研究，然后每位评委应相应地给出分数。最后，列出每位评委的意见，同时保留评委的独特身份，以及分数和评委姓名，并给出意见的最终总结。",
    additional_info=proj_content,
    id="0",
)
```

- **Task 内容**：要交给 Workforce 处理的具体工作需求，例如“请评审这个项目，给出评分和总结意见”。
    
- **附加信息**：`additional_info` 可以储存项目背景描述等重要材料，Workforce 会在任务的拆解和传递过程中为各智能体保持这部分信息不变。
    
- **唯一标识**：`id` 用于标记任务编号，方便后续跟踪任务结果。
    

  

**5. 处理任务并获取结果**

  

最后，通过下面这行指令，Workforce 就会把任务分发给各个智能体进行协作，完成后可从 `task.result` 中获取最终的整合结果。

  

```Python
task = workforce.process_task(task)
print(task.result)
```

  

通过以上步骤，我们成功地搭建了一个“黑客松评审团”多智能体系统：

1. **多个性格鲜明的评审**——投资人、工程师、AI 创业者、开源社区贡献者；
    
2. **辅助性搜索者**——为评审提供最新的项目信息；
    
3. **Workforce 协同**——统一调度、分配任务，并整合多方意见得到最终结果。

# 3.4 作业

## 3.4.1 给上面的简单实践新增一个agent，重新编排功能。

增加预算员，针对简单旅程是有预算限制的，希望未来规划的预算是在算范围内。

```python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType
from camel.messages import BaseMessage
from camel.societies.workforce import Workforce
from camel.toolkits import SearchToolkit
from camel.tasks import Task
from camel.toolkits import FunctionTool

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

# 创建一个 Workforce 实例

workforce = Workforce(description="旅游攻略制作与评估工作组",new_worker_agent_kwargs={'model':model},coordinator_agent_kwargs={'model':model},task_agent_kwargs={'model':model})

  

search_tool = FunctionTool(SearchToolkit().search_duckduckgo)

  

search_agent = ChatAgent(
	system_message="""你是一个专业的旅游信息搜索助手。你的职责是:
		1. 搜索目的地的主要景点信息
		2. 搜索当地特色美食信息
		3. 搜索交通和住宿相关信息
		请确保信息的准确性和实用性。""",
	model=model,
	tools=[search_tool],
	output_language='中文'
)

  

planner_agent = ChatAgent(
	system_message="""你是一个专业的旅行规划师。你的职责是:
		1. 根据景点分布规划合理的游览顺序
		2. 为每天安排适量的景点和活动
		3. 考虑用餐、休息等时间
		4. 注意不同季节的特点
		请确保行程安排合理且具有可行性。""",
	model=model,
	output_language='中文'
)

  

reviewer_agent = ChatAgent(
	system_message="""你是一个经验丰富的旅行爱好者。你的职责是:
		1. 从游客角度评估行程的合理性
		2. 指出可能的问题和改进建议
		3. 补充实用的旅行小贴士
		4. 评估行程的性价比
		请基于实际旅行经验给出中肯的建议。""",
	model=model,
	output_language='中文'
)

  

budgeter_agent = ChatAgent(
	system_message="""你是一个专业的旅行预算规划师。你的职责是:
		1. 根据景点分布和活动安排，计算出合理的预算
		2. 考虑交通、住宿、餐饮等费用
		3. 提供详细的预算明细
		4. 总预算金额不高于20000 元
		请确保预算合理且具有可行性。""",
	model=model,
	output_language='中文'
)

# 添加一个执行网页搜索的Agent
workforce.add_single_agent_worker(
	"一个能够执行网页搜索的Agent", worker=search_agent,
)

  

# 添加工作节点

workforce.add_single_agent_worker(
	"负责搜索目的地相关信息",
	worker=search_agent
).add_single_agent_worker(
	"负责制定详细行程规划",
	worker=planner_agent
).add_single_agent_worker(
	"负责从游客角度评估行程",
	worker=reviewer_agent
).add_single_agent_worker(
	"负责预算规划",
	worker=budgeter_agent
)

  

from camel.tasks import Task

# 创建一个用于测试的任务
task = Task(
	content="规划一个3天的东京旅行计划。",
	id="0", # id可以是任何标记字符串
)

task = workforce.process_task(task)

print(task.result)
```

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch3/07.png)

## 3.4.2  用 workforce 实现自己的智能体（小说家）

```python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType
from camel.messages import BaseMessage
from camel.societies.workforce import Workforce
from camel.toolkits import SearchToolkit
from camel.tasks import Task
from camel.toolkits import FunctionTool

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

# 创建一个小说创作工作组

workforce = Workforce(
	description="小说创作与评估工作组",
	new_worker_agent_kwargs={'model':model},
	coordinator_agent_kwargs={'model':model},
	task_agent_kwargs={'model':model}
)

# 创建故事构思者

story_ideator = ChatAgent(
	system_message="""你是一个富有创造力的故事构思者。你的职责是:
		1. 构思引人入胜的故事情节
		2. 设计丰富立体的人物角色
		3. 设定合理的故事背景
		4. 规划故事发展脉络
		请确保故事具有创新性和吸引力。""",
	model=model,
	output_language='中文'
)

# 创建写作专家
writer = ChatAgent(
	system_message="""你是一个专业的小说写作者。你的职责是:
		1. 将故事大纲转化为精彩的文字
		2. 运用适当的写作技巧
		3. 注意情节节奏的把控
		4. 塑造生动的人物形象
		请确保文字优美,故事生动。""",
	model=model,
	output_language='中文'
)

  

# 创建文学编辑

editor = ChatAgent(
	system_message="""你是一个严谨的文学编辑。你的职责是:
		1. 检查文字错误和逻辑问题
		2. 评估故事结构的合理
		3. 提出修改建议
		4. 把控作品的整体质量
		请基于专业角度给出建设性意见。""",
	model=model,
	output_language='中文'
)

  

# 创建市场顾问

market_advisor = ChatAgent(
	system_message="""你是一个资深的市场顾问。你的职责是:
		1. 评估作品的市场潜力
		2. 分析目标读者群
		3. 提供营销建议
		4. 预测可能的市场反响
		请从商业角度提供专业建议。""",
	model=model,
	output_language='中文'
)

  

# 构建工作流程

workforce.add_single_agent_worker(
	"负责故事构思",
	worker=story_ideator
).add_single_agent_worker(
	"负责文字创作",
	worker=writer
).add_single_agent_worker(
	"负责作品编辑",
	worker=editor
).add_single_agent_worker(
	"负责市场评估",
	worker=market_advisor
)

# 创建测试任务
task = Task(
	content="创作一个5000字的科幻短篇小说,主题是'人工智能与人类的共存'。",
	id="1",
)

task = workforce.process_task(task)
print(task.result)
```
![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch3/08.png)
