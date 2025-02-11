
# 1. 环境安装
## 1.1 获取Camel

需要环境的要求，Python 版本 3.10+，我自己的环境使用的是 3.10 
```bash
python --version
```
### 1.1.1 PyPI方式
```bash
pip install camel-ai

#####
#体验完整功能，还需要安装额外的依赖项(本文档代码基于camel-ai 0.2.19版本运行)
#####
pip install "camel-ai[all]==0.2.19"
```

### 1.1.2 Poetry 源代码安装

```bash
# 安装 Poetry
curl -sSL https://install.python-poetry.org | python3 -
# 克隆代码仓
git clone -b v0.2.19 https://github.com/camel-ai/camel.git
cd camel
poetry env use python3.10
poetry shell
poetry install -E all
```

### 1.1.3 Conda 源代码安装

我常用 conda 管理环境，本次课程学习也是使用 conda 完成配置
```bash
conda create --name camel python=3.10
conda activate camel
git clone -b v0.2.19 https://github.com/camel-ai/camel.git
cd camel
pip install -e .[all]
```
安装正常完成。

## 1.2 API设置
### 1.2.1 获取API Key
通过 modelscope 魔搭，获取 api key，之前有使用，就不用设置了，直接拿来用。
### 1.2.2 使用API调用模型

使用CAMEL中的ChatAgent模块来简单调用一下模型,测试一下环境和 api key

使用语言模型
```python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType

from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key
)

agent = ChatAgent(
	model=model,
	output_language='中文'
)

response = agent.step("你好，你是谁？")
print(response.msgs[0].content)
```

使用多模态模型
```python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType
from camel.messages import BaseMessage

from io import BytesIO
import requests
from PIL import Image

from dotenv import load_dotenv
import os
load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/QVQ-72B-Preview",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key,
	model_config_dict={
		"max_tokens": 2048
	}
)

agent = ChatAgent(
	model=model,
	output_language='中文'
)

# 图片URL
url = "https://img0.baidu.com/it/u=2205376118,3235587920&fm=253&fmt=auto&app=120&f=JPEG?w=846&h=800"
response = requests.get(url)
img = Image.open(BytesIO(response.content))

user_msg = BaseMessage.make_user_message(
	role_name="User",
	content="请描述这张图片的内容",
	image_list=[img] # 将图片放入列表中
)

response = agent.step(user_msg)
print(response.msgs[0].content)
```

```python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType
from camel.messages import BaseMessage

from io import BytesIO
import requests
from PIL import Image

from dotenv import load_dotenv
import os
load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/QVQ-72B-Preview",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key
)

agent = ChatAgent(
	model=model,
	output_language='中文'
)

# 图片URL
url = "https://img0.baidu.com/it/u=2205376118,3235587920&fm=253&fmt=auto&app=120&f=JPEG?w=846&h=800"
response = requests.get(url)
img = Image.open(BytesIO(response.content))

user_msg = BaseMessage.make_user_message(
	role_name="User",
	content="请描述这张图片的内容",
	image_list=[img] # 将图片放入列表中
)

response = agent.step(user_msg)
print(response.msgs[0].content)
```
这两个例子执行的结果是：
![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch1/1.png)

发现有一行 WARNING - Invalid or missing `max_tokens` in `model_config_dict`. Defaulting to 999_999_999 tokens.
检查 API Doc https://docs.camel-ai.org/camel.models.html#camel.models.ModelFactory
class.camel.models.ModelFactory 中 **model_config_dict** (_Optional__[__Dict__]_) – A dictionary that will be fed into the backend constructor. (default: `None`)，但是添加代码后，确实会消除这行 warning
```python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType
from camel.messages import BaseMessage

from io import BytesIO
import requests
from PIL import Image

from dotenv import load_dotenv
import os
load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/QVQ-72B-Preview",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key,
	model_config_dict={
		"max_tokens": 2048
	}
)

agent = ChatAgent(
	model=model,
	output_language='中文'
)

# 图片URL
url = "https://img0.baidu.com/it/u=2205376118,3235587920&fm=253&fmt=auto&app=120&f=JPEG?w=846&h=800"
response = requests.get(url)
img = Image.open(BytesIO(response.content))

user_msg = BaseMessage.make_user_message(
	role_name="User",
	content="请描述这张图片的内容",
	image_list=[img] # 将图片放入列表中
)

response = agent.step(user_msg)
print(response.msgs[0].content)
```

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch1/2.png)

## 1.3 Hello CAMEL！
### 1.3.1 尝试RolePlaying

```python
from colorama import Fore
from camel.societies import RolePlaying
from camel.utils import print_text_animated
from camel.models import ModelFactory
from camel.types import ModelPlatformType

from dotenv import load_dotenv
import os
load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key
)

def main(model=model, chat_turn_limit=50) -> None:
	task_prompt = "为股票市场开发一个交易机器人"#设置任务目标
	role_play_session = RolePlaying(
		assistant_role_name="Python 程序员",#设置AI助手角色名
		assistant_agent_kwargs=dict(model=model),
		user_role_name="股票交易员",#设置用户角色名，在roleplay中，user用于指导AI助手完成任务
		user_agent_kwargs=dict(model=model),
		task_prompt=task_prompt,
		with_task_specify=True,
		task_specify_agent_kwargs=dict(model=model),
		output_language='中文'#设置输出语言
		#output_language='ZH'
		#output_language='Chinese'
	)
	print(
		Fore.GREEN
		+ f"AI 助手系统消息:\n{role_play_session.assistant_sys_msg}\n"
	)
	print(
		Fore.BLUE 
		+ f"AI 用户系统消息:\n{role_play_session.user_sys_msg}\n"
	)
	
	print(
		Fore.YELLOW 
		+ f"原始任务提示:\n{task_prompt}\n"
	)
	print(
		Fore.CYAN 
		+ "指定的任务提示:"
		+ f"\n{role_play_session.specified_task_prompt}\n"
	)
	print(
		Fore.RED 
		+ f"最终任务提示:\n{role_play_session.task_prompt}\n"
	)
	
	n = 0
	input_msg = role_play_session.init_chat()
	while n < chat_turn_limit:
		n += 1
		assistant_response, user_response = role_play_session.step(input_msg)
	
	if assistant_response.terminated:
		print(
			Fore.GREEN
			+ (
				"AI 助手已终止。原因: "
				f"{assistant_response.info['termination_reasons']}."
			)
		)
		break
	if user_response.terminated:
		print(
			Fore.GREEN
			+ (
				"AI 用户已终止。"
				f"原因: {user_response.info['termination_reasons']}."
			)
		)
		break
	
	print_text_animated(
		Fore.BLUE + f"AI 用户:\n\n{user_response.msg.content}\n"
	)

	print_text_animated(
		Fore.GREEN + "AI 助手:\n\n"
		f"{assistant_response.msg.content}\n"
	)
	
	if "CAMEL_TASK_DONE" in user_response.msg.content:
		break
	
	input_msg = assistant_response.msg
	
if __name__ == "__main__":
	main()
```

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch1/4.png)

### 1.3.2 尝试其他模型的不同输出语言

```python
from colorama import Fore

from camel.configs import ZhipuAIConfig
from camel.societies import RolePlaying
from camel.utils import print_text_animated
from camel.models import ModelFactory
from camel.types import ModelPlatformType,ModelType
from camel.agents import ChatAgent
from dotenv import load_dotenv

import os
load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key
)

agent = ChatAgent(
	system_message="你是一个好奇的智能体，正在探索宇宙的奥秘。",
	model=model,
	output_language='中文'
)
response = agent.step("你好，请介绍下你自己！")
print(agent.system_message)
print(response.msgs[0].content)

agent = ChatAgent(
	system_message="你是一个好奇的智能体，正在探索宇宙的奥秘。",
	model=model,
	output_language='English'
)

#agent.output_language = 'English'
response = agent.step("你好，请介绍下你自己！")
print(agent.system_message)
print(response.msgs[0].content)

agent = ChatAgent(
	system_message="你是一个好奇的智能体，正在探索宇宙的奥秘。",
	model=model,
	output_language='JP-jp'
)

#agent.output_language = 'JP-jp'
response = agent.step("你好，请介绍下你自己！")
print(agent.system_message)
print(response.msgs[0].content)
```
![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch1/3.png)

output_language，类似于 prompt 约束 response 的语言种类，注意的是，他只在 init 才能被设置，之后更改并不起作用。
## 1.4 作业
### 1.4.1 基础作业

前面已经完成了 role_playing.py。
下面表述一下自己的理解
1. task_prompt 是最终任务，user_role 可以理解为表述需求和业务，assistant 就是程序员来实现代码
2. chat_turn_limit 在 可以设置的，表示要完成多少轮的迭代
3. 在迭代轮内，大家不停的对话并持续迭代
4. 如果有报错或迭代完成，停止对话
### 1.4.2 进阶作业
自己开脑洞，例如我要自己做饭，task_prompt就是做饭的主题
task_prompt：为西安的朋友烧一桌上海菜
assistant_role_name：厨师
user_role_name：美食家
```python
from colorama import Fore
from camel.societies import RolePlaying
from camel.utils import print_text_animated
from camel.models import ModelFactory
from camel.types import ModelPlatformType
from dotenv import load_dotenv

import os
load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key
)

def main(model=model, chat_turn_limit=10) -> None:
	task_prompt = "为西安的朋友做一桌上海美食"#设置任务目标
	role_play_session = RolePlaying(
		assistant_role_name="厨师",#设置AI助手角色名
		assistant_agent_kwargs=dict(model=model),
		user_role_name="美食家",#设置用户角色名，在roleplay中，user用于指导AI助手完成任务
		user_agent_kwargs=dict(model=model),
		task_prompt=task_prompt,
		with_task_specify=True,
		task_specify_agent_kwargs=dict(model=model),
		output_language='中文'#设置输出语言
	)
	
	print(
		Fore.GREEN
		+ f"AI 助手系统消息:\n{role_play_session.assistant_sys_msg}\n"
	)

	print(
		Fore.BLUE + f"AI 用户系统消息:\n{role_play_session.user_sys_msg}\n"
	)
	print(Fore.YELLOW + f"原始任务提示:\n{task_prompt}\n")

	print(
		Fore.CYAN
		+ "指定的任务提示:"
		+ f"\n{role_play_session.specified_task_prompt}\n"
	)
	print(Fore.RED + f"最终任务提示:\n{role_play_session.task_prompt}\n")

  

	n = 0
	input_msg = role_play_session.init_chat()
	while n < chat_turn_limit:
		n += 1
		assistant_response, user_response = role_play_session.step(input_msg)
		
	if assistant_response.terminated:
		print(
			Fore.GREEN
			+ (
			"AI 助手已终止。原因: "
			f"{assistant_response.info['termination_reasons']}."
			)
		)
		
		break
		
	if user_response.terminated:
		print(
			Fore.GREEN
			+ (
			"AI 用户已终止。"
			f"原因: {user_response.info['termination_reasons']}."
			)
		)
		break
	print_text_animated(
		Fore.BLUE + f"AI 用户:\n\n{user_response.msg.content}\n"
		)

	print_text_animated(
		Fore.GREEN + "AI 助手:\n\n"
		f"{assistant_response.msg.content}\n"
	)
	if "CAMEL_TASK_DONE" in user_response.msg.content:
		break
	
	input_msg = assistant_response.msg

if __name__ == "__main__":
	main()
```

输出的内容和我设想的差不多，他不止会写代码，还是你的生活百事通
![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch1/5.png)


一点思考，曾经想通过 uv 做虚拟环境，发现 pip install 时报错，而 conda 执行并不会报错。
```bash
mkdir camel
uv venv camel --python 3.10
source camel/bin/activate
cd camel
git clone -b v0.2.20a1 https://github.com/camel-ai/camel.git
uv pip install -e .[all]
```

× No solution found when resolving dependencies:
  ╰─▶ Because only defusedxml<0.8.0rc2 is available and openbb-oecd==1.3.5 depends on defusedxml>=0.8.0rc2, we can conclude
      that openbb-oecd==1.3.5 cannot be used.
      And because only openbb-oecd<=1.3.5 is available and openbb==4.3.5 depends on openbb-oecd>=1.3.5, we can conclude that
      openbb==4.3.5 cannot be used.
      And because only openbb<=4.3.5 is available and camel-ai[all]==0.2.20a1 depends on openbb>=4.3.5, we can conclude that
      camel-ai[all]==0.2.20a1 cannot be used.
      And because only camel-ai[all]==0.2.20a1 is available and you require camel-ai[all], we can conclude that your
      requirements are unsatisfiable.

      hint: defusedxml was requested with a pre-release marker (e.g., defusedxml>=0.8.0rc2), but pre-releases weren't
      enabled (try: `--prerelease=allow`)
  
