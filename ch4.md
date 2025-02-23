
在CAMEL框架下如何构建和应用RAG（Retrieval-Augmented Generation）技术。
介绍关键模块，包括存储、加载器、嵌入、检索器，以及如何搭建知识库和评估RAG应用。

# 4.1 RAG的组件介绍

## 4.1.1 RAG 简介

检索增强生成（RAG，Retrieval-Augmented Generation），是一种通过从外部资源获取事实来提高生成式AI模型准确性和可靠性的技术。检索增强生成为模型提供了可引用的来源，实现相对简单，用户可以与数据存储库进行交互，几乎任何企业都可以将其技术手册、政策手册、视频或日志转化为知识库，以提升LLM的能力。这些资源可以支持诸如客户服务、员工培训和开发者生产力等用例。

## 4.1.2 Loaders

### 4.1.2.1 基本概念

Loaders是CAMEL框架中用于数据加载和预处理的模块。在 **CAMEL 框架** 中，引入了两个 IO 模块：**Base IO** 和 **Unstructured IO**，用于处理多种文件类型以及非结构化数据的处理。
还新增了四种数据读取器：**Apify Reader**、**Chunkr Reader**、**Firecrawl Reader** 和 **Jina_url Reader**，这些读取器能够从外部获取数据，从而提升数据集成与分析的能力。

### 4.1.2.2 Base IO 模块

**Base IO 模块**专注于与文件相关的基础输入/输出操作，提供了表示、读取和处理多种文件格式的功能。

该模块旨在读取各种格式的文件，提取其内容，并将其表示为 **File 对象**，每个对象都针对特定的文件类型进行了专门设计以便高效处理。

以下是一个例子：

```Python
from io import BytesIO
from camel.loaders import create_file_from_raw_bytes

# 读取pdf文件
with open("Ghostscript.pdf", "rb") as file:
	file_content = file.read()

# 使用create_file函数根据文件扩展名创建对象
file_obj = create_file_from_raw_bytes(file_content, "test.pdf")


# 获取并打印文件基本信息
# 打印文件唯一标识符
print(f"File ID: {file_obj.file_id}")
# 打印文件元数据
print(f"Metadata: {file_obj.metadata}")

# 获取File对象的内容
# 打印第一页内容
print(f"Page Content: {file_obj.docs[0]['page_content']}")
# 打印第二页内容
print(f"Page Content: {file_obj.docs[1]['page_content']}")
# 打印第三页内容
print(f"Page Content: {file_obj.docs[2]['page_content']}")

# 显示所有页面的内容
for page_num, doc in enumerate(file_obj.docs, 1):
	print(f"\n=== 第 {page_num} 页 ===")
	print(f"Page Content: {doc['page_content']}")

# 打印总页数
print(f"\n总页数: {len(file_obj.docs)}")

# 显示原始字节长度
print(f"Raw Bytes length: {len(file_obj.raw_bytes)}")
# 显示前100个字节的十六进制表示
print(f"Raw Bytes (hex): {file_obj.raw_bytes[:100].hex()}")
# 打印原始字节信息（用于调试）
print(f"Raw Bytes: {file_obj.raw_bytes}")
```

当pdf 有多页的时候，可以遍历列表 file_obj.docs，file_obj.docs是一个列表，包含了 PDF 文件的所有页面，每个页面是一个字典，包含页面的内容和其他信息，例如：file_obj.docs[0] 是第一页，file_obj.docs[1] 是第二页。len(file_obj.docs) 可以返回 pdf 的总页数。

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch4/01.png)

### 4.1.2.3 Unstructured IO 模块

**Unstructured IO 模块** 专注于非结构化数据的处理、解析和加工。它提供了以下工具和功能：解析文件或URL、清洗数据、提取特定信息、为不同平台准备数据元素以及对数据进行分块处理。该模块的核心在于其高级ETL（提取、转换、加载）能力，可以对非结构化数据进行操作，使其适用于诸如 **检索增强生成（RAG）**等多种应用场景。

要开始使用 **Unstructured IO 模块**，首先需要导入模块并初始化其实例。初始化后，可以利用该模块执行多种功能，例如解析、清洗、提取数据，并与云服务（如 AWS S3 和 Azure）集成。

以下是一个基本例子
**使用** **`parse_file_or_url`** **方法可以从文件或 URL 中加载并解析非结构化数据。以下是如何利用此方法的指导示例：**

```Python
from camel.loaders import UnstructuredIO
uio = UnstructuredIO()
#设置一个url示例
example_url = ("https://hub.baai.ac.cn/view/41733")
elements = uio.parse_file_or_url(example_url)
print(("\n\n".join([str(el) for el in elements])))
```
![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch4/02.png)

 也可以用print(("\n".join([str(el) for el in elements])))，这样文字之间不会有空行。

**利用** **`clean_text_data`** **进行多文本数据清洗**

```Python
# 设置示例脏文本
example_dirty_text = ("\x93Some dirty text â€™ with extra spaces and – dashes.一些包含额外空格和破折号的脏文本â€™。")
# 设置清理选项   
options = [
    ('replace_unicode_quotes', {}),  # 替换Unicode引号
    ('clean_dashes', {}),           # 清理破折号
    ('clean_non_ascii_chars', {}),  # 清理非ASCII字符
    ('clean_extra_whitespace', {}), # 清理多余空白
]
cleaned_text = uio.clean_text_data(text=example_dirty_text,
                                   clean_options=options)
print(cleaned_text)
```

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch4/03.png)

**目前支持的清理操作**:

- replace_unicode_quotes: 将Unicode引号替换为标准引号
- clean_dashes: 清理破折号，统一格式
- clean_non_ascii_chars: 清理非ASCII字符
- clean_extra_whitespace: 清理多余空白
- clean_bullets: 清理项目符号
- clean_ordered_bullets: 清理有序列表符号
- clean_postfix: 清理后缀
- clean_prefix: 清理前缀
- clean_trailing_punctuation: 清理尾部标点
- group_broken_paragraphs: 合并断开的段落
- remove_punctuation: 移除标点符号
- bytes_string_to_string: 将字节字符串转换为普通字符串
- translate_text: 翻译文本

  

**利用** **`extract_data_from_text`** **进行文本提取操作****，下面是一个抽取文本中邮件地址的范例。**

```Python
# 设置示例文本用于提取
example_email_text = "你可以通过example@email.com联系我"
extracted_text = uio.extract_data_from_text(text=example_email_text,extract_type="extract_email_address")
print(extracted_text)
```

```Plain
>>> ['example@email.com']
```

`extract_data_from_text`同样有多种使用方法，更具体的使用方法可以看源码的相关注释。

  

**使用** **`chunk_elements`** **方法对内容进行分块处理**

```Python
chunks = uio.chunk_elements(elements=elements,chunk_type="chunk_by_title")

for chunk in chunks:
    print(chunk)
    print("\n" + "-" * 80)
```

```Plain
>>> The Empire State Building was lit in green and white to celebrate the Philadelphia Eagles’ victory in the NFC Championship game on Sunday – a decision that’s sparked a bit of a backlash in the Big Apple.

>>>  The Eagles advanced to the Super Bowl for the first time since 2018 after defeating the San Francisco 49ers 31-7, and the Empire State Building later tweeted how it was marking the occasion.

>>>  --------------------------------------------------------------------------------
>>>  Fly @Eagles Fly! We’re going Green and White in honor of the Eagles NFC Championship Victory. pic.twitter.com/RNiwbCIkt7— Empire State Building (@EmpireStateBldg)
```

使用 `stage_elements` 方法进行元素分阶段处理

```Plain
staged_element = uio.stage_elements(elements=elements,stage_type="stage_for_baseplate")
print(staged_element)
```

```Plain
>>> {'rows': [{'data': {'type': 'UncategorizedText', 'element_id': 'e78902d05b0cb1e4c38fc7a79db450d5', 'text': 'CNN\n        \xa0—'}, 'metadata': {'filetype': 'text/html', 'languages': ['eng'], 'page_number': 1, 'url': 'https://www.cnn.com/2023/01/30/sport/empire-state-building-green-philadelphia-eagles-spt-intl/index.html', 'emphasized_text_contents': ['CNN'], 'emphasized_text_tags': ['span']}}, ...
```

以下是使用 **Unstructured IO 模块**的基础指南。想要了解更多高级用法，请参考具体方法的文档以及相关资源。 [Unstructured IO Documentation](https://unstructured-io.github.io/unstructured/).


将教材上的实验一下
```python
from camel.loaders import UnstructuredIO
uio = UnstructuredIO()
#设置一个url示例

example_url = ("https://hub.baai.ac.cn/view/41733")
elements = uio.parse_file_or_url(example_url)

#print(("\n".join([str(el) for el in elements])))

  

# 设置示例脏文本

example_dirty_text = ("\x93Some dirty text â€™ with extra spaces and – dashes.一些包含额外空格和破折号的脏文本â€™。")

  

print(f"raw_text: {example_dirty_text}")

# 设置清理选项

options = [

('replace_unicode_quotes', {}), # 替换Unicode引号

('clean_dashes', {}), # 清理破折号

('clean_non_ascii_chars', {}), # 清理非ASCII字符

('clean_extra_whitespace', {}), # 清理多余空白

]

cleaned_text = uio.clean_text_data(text=example_dirty_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

# 创建一个包含各种需要清理的元素的原始文本

raw_text = """

"测试文本" 'Hello World' "你好世界"

  

1. First item — with dash

2. Second item – another dash

3. Third item → with arrow

  

• Unordered item①

• Another item™

• Third item®

  

Extra spaces between words

  

Some text with non‑ASCII chars：测试¥€£

  

Some broken

paragraph that should

be merged.

  

Multiple!!!!! punctuation marks?????

  

This is a byte string: b'Hello World'

  

最后一行有多余空格和标点符号... !!!

"""

# 设置清理选项

options = [

('replace_unicode_quotes', {}), # 替换Unicode引号

('clean_dashes', {}), # 清理破折号

('clean_non_ascii_chars', {}), # 清理非ASCII字符

('clean_extra_whitespace', {}), # 清理多余空白

('clean_bullets', {}), # 清理项目符号

('clean_ordered_bullets', {}), # 清理有序列表符号

#('clean_postfix', {}), # 清理后缀

#('clean_prefix', {}), # 清理前缀

('clean_trailing_punctuation', {}), # 清理尾部标点

('group_broken_paragraphs', {}), #合并断开的段落

('remove_punctuation', {}), # 移除标点符号

('bytes_string_to_string', {}), # 将字节字符串转换为普通字符串

('translate_text', {}), # 翻译文本

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

# 替换 unicode 引号

# Returns "“A lovely quote!”"

raw_text = "\x93A lovely quote!\x94"

# Returns ""‘A lovely quote!’"

#raw_text = "\x91A lovely quote!\x92"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('replace_unicode_quotes', {}), # 替换Unicode引号

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

# 替换破折号

# Returns "ITEM 1A: RISK FACTORS"

raw_text = "ITEM 1A: RISK-FACTORS\u2013"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('clean_dashes', {}), # 清理破折号

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#clean_non_ascii_chars

raw_text = "\x88This text contains ®non-ascii characters!●"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('clean_non_ascii_chars', {}), # 清理非ASCII字符

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#clean_extra_whitespace

raw_text = "ITEM 1A: RISK-FACTORS"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('clean_extra_whitespace', {}), # 清理多余空白

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#clean_bullets

raw_text = "● An excellent point!● ●●"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('clean_bullets', {}), # 清理项目符号

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#clean_ordered_bullets

raw_text = "1.1 This is a very important point"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('clean_ordered_bullets', {}), # 清理有序列表符号

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#clean_postfix

raw_text = "The end! END"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('clean_postfix', {

'pattern': r'\s*(END|end)$' # 匹配后缀 的正则式

}), # 清理后缀

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#clean_prefix

raw_text = "SUMMARY: This is the best summary of all time!"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('clean_prefix', {

'pattern': r'\s*^(SUMMARY|DESCRIPTION):' # 匹配前缀 的正则式

}), # 清理前缀

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#clean_trailing_punctuation

raw_text = "ITEM 1A: RISK FACTORS."

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('clean_trailing_punctuation', {}), # 清理尾部标点

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#group_broken_paragraphs

import re

raw_text = """The big brown fox

  

was walking down the lane.

  
  

At the end of the lane, the

  

fox met a bear."""

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('group_broken_paragraphs', {

'paragraph_split': re.compile(r"(\s*\n\s*){3}") # 匹配段落结束的正则式

}), # 合并断开的段落

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#remove_punctuation

raw_text = "“A lovely quote!？”"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('remove_punctuation', {}), # 移除标点符号

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#bytes_string_to_string

raw_text = "Hello ð\x9f\x98\x80"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('bytes_string_to_string', {

'encoding': 'utf-8'

}), # 将字节字符串转换为普通字符串

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")

  

#translate_text

raw_text = "Я тоже можно переводать русский язык!"

print(f"raw_text: {raw_text}")

# 设置清理选项

options = [

('translate_text', {

'target_lang': 'en',

'source_lang': 'ru'

}), # 翻译文本

('translate_text', {

'target_lang': 'zh',

'source_lang': 'en'

}), # 翻译文本

]

cleaned_text = uio.clean_text_data(text=raw_text,

clean_options=options)

print(f"cleaned_text: {cleaned_text}")
```

前缀和后缀的处理，需要输入正则表达式的参数，多行处理合并也需要，只是他们的正则写法不同。

translate_text 翻译的  pip install sacremoses, 使用的 NLP 是Helsinki-NLP/opus-mt-ru-en 模型，Helsinki-NLP/opus-mt-en-zh 模型。 直接从 ru 转 zh 没有这个模型。

### 4.1.2.4 Apify Reader 

Apify Reader 提供了一个 Python 接口，用于与 Apify 平台交互，以实现 Web 工作流的自动化。你可以在这里获取所需要的[APIKEY](https://console.apify.com/settings/integrations)。

初始化客户端，设置所需参数。

```Python
from camel.loaders import Apify
import os

os.environ["APIFY_API_KEY"] = "你的apikey"

apify = Apify()

run_input = {
    "startUrls": [{"url": "https://www.camel-ai.org/"}],
    "maxCrawlDepth": 0,
    "maxCrawlPages": 1,
}
actor_result = apify.run_actor(
    actor_id="apify/website-content-crawler", run_input=run_input
)
```

检索结果数据库 ID 并使用 get_dataset_items 方法访问它。

```Python
dataset_result = apify.get_dataset_items(
    dataset_id=actor_result["defaultDatasetId"]
)

print(dataset_result)

>>>
[{'url': 'https://www.camel-ai.org/', 'crawl': {'loadedUrl': 'https://www.camel-ai.org/', 'loadedTime': '2025-02-06T07:11:19.056Z', 'referrerUrl': 'https://www.camel-ai.org/', 'depth': 0, 'httpStatusCode': 200}, 'metadata': {'canonicalUrl': 'https://www.camel-ai.org/', 'title': 'CAMEL-AI', 'description': 'CAMEL-AI.org is the 1st LLM multi-agent framework and an open-source community dedicated to finding the scaling law of agents.', 'author': None, 'keywords': None, 'languageCode': 'en', 'openGraph': [{'property': 'og:title', 'content': 'CAMEL-AI'}, {'property': 'og:description', 'content': 'CAMEL-AI.org is the 1st LLM multi-agent framework and an open-source community dedicated to finding the scaling law of agents.'}, {'property': 'twitter:title', 'content': 'CAMEL-AI'}, {'property': 'twitter:description', 'content': 'CAMEL-AI.org is the 1st LLM multi-agent framework and an open-source community dedicated to finding the scaling law of agents.'}, {'property': 'og:type', 'content': 'website'}], 'jsonLd': None, 'headers': {'content-type': 'text/html', 'transfer-encoding': 'chunked', 'connection': 'keep-alive', 'date': 'Wed, 05 Feb 2025 21:46:50 GMT', 'cf-ray': '90d61869d8a0ef20-PDX', 'cf-cache-status': 'MISS', 'content-encoding': 'gzip', 'last-modified': 'Wed, 05 Feb 2025 21:46:50 GMT', 'strict-transport-security': 'max-age=31536000', 'surrogate-control': 'max-age=432000', 'surrogate-key': 'www.camel-ai.org 6659a154491a54a40551bc78 pageId:6686a2bcb7ece5fb40457491 679b765c27842bdba036423f 668181a0a818ade34e653b24 6659a155491a54a40551bd7e', 'x-lambda-id': 'ce2c42a4-c711-4bd7-b262-58374d893ffa', 'set-cookie': '_cfuvid=55wNMTV.q_HQ_jKuXybjfL5A9sxw0Wd30vX5Ff26cJA-1738792010775-0.0.1.1-604800000; path=/; domain=.cdn.webflow.com; HttpOnly; Secure; SameSite=None', 'x-cluster-name': 'us-west-2-prod-hosting-red', 'vary': 'Accept-Encoding', 'x-cache': 'Hit from cloudfront', 'via': '1.1 6a783450a00c2b23baf9dd1c4a552cb0.cloudfront.net (CloudFront)', 'x-amz-cf-pop': 'LAX54-P3', 'x-amz-cf-id': 't9nN-HwYopeCl40sOYSwOcFNJJT3I_KFOsxZuiD3I_23GLC9K5OEBA==', 'age': '33862'}}, 'screenshotUrl': None, 'text': 'Building Multi-AgentSystems for World Simu_\nCAMEL’s multi-agent approach streamlines large-scale synthetic data creation and labeling. By assigning different specialized roles to each agent, it encourages dynamic, chain-of-thought collaborations that yield high-quality outputs. The orchestrated interaction ensures comprehensive coverage of data variations and consistency across domains. This makes it ideal for generating training sets, question-answer pairs, or other structured content.\nCAMEL powers automated workflows by breaking down complex tasks among coordinated agents. Each agent assumes a specific role, collaborating through an iterative conversational framework. This reduces manual intervention, minimizes errors, and accelerates solution delivery—especially useful for repetitive or logic-intensive processes.\nCAMEL enables simulations of dynamic, interactive worlds. Agents act as entities with distinct personas, communicating and responding in real time. This setup can be used for modeling scenarios, building interactive storylines, or testing multi-layered strategies. By capturing the nuances of diverse viewpoints, CAMEL creates immersive simulations for experimentation, training, and creative exploration.', 'markdown': '# Building Multi-AgentSystems for World Simu\\_\n\nCAMEL’s multi-agent approach streamlines large-scale synthetic data creation and labeling. By assigning different specialized roles to each agent, it encourages dynamic, chain-of-thought collaborations that yield high-quality outputs. The orchestrated interaction ensures comprehensive coverage of data variations and consistency across domains. This makes it ideal for generating training sets, question-answer pairs, or other structured content.\n\n![](https://cdn.prod.website-files.com/6659a154491a54a40551bc78/672e156ad52bd8476c306541_Customise%20agents.png)\n\nCAMEL powers automated workflows by breaking down complex tasks among coordinated agents. Each agent assumes a specific role, collaborating through an iterative conversational framework. This reduces manual intervention, minimizes errors, and accelerates solution delivery—especially useful for repetitive or logic-intensive processes.\n\n![](https://cdn.prod.website-files.com/6659a154491a54a40551bc78/672e1566bf0de60de5388268_Multi-agent.png)\n\nCAMEL enables simulations of dynamic, interactive worlds. Agents act as entities with distinct personas, communicating and responding in real time. This setup can be used for modeling scenarios, building interactive storylines, or testing multi-layered strategies. By capturing the nuances of diverse viewpoints, CAMEL creates immersive simulations for experimentation, training, and creative exploration.\n\n![](https://cdn.prod.website-files.com/6659a154491a54a40551bc78/672e1566b57b7e778cfe6253_Data%20Generation.png)'}]
```

这个函数通常用于从Apify平台获取爬取或处理后的数据，以便在后续程序中使用这些数据。

### 4.1.2.5 Chunkr Reader

### 4.1.2.6 Firecrawl Reader

可以从[此处](https://www.firecrawl.dev/)获得你的FirecrawlAPI

Firecrawl Reader 提供了一个 Python 接口来与 Firecrawl API 交互，允许用户将网站转换为大型语言模型可读的 markdown 格式。

初始化客户端并设置要从中检索信息的 URL。当状态为 “completed” 时，信息检索已完成并可供阅读。

```Python
from camel.loaders import Firecrawl

os.environ["FIRECRAWL_API_KEY"] = "你的apikey"

firecrawl = Firecrawl()

response = firecrawl.crawl(url="https://www.camel-ai.org/about")
print(response["status"])

>>>
completed
```

直接从返回的结果中检索信息。

```Python
print(response["data"][0]["markdown"])
```

```Python
>>>Camel-AI Team

We are finding the  
scaling law of agent

🐫 CAMEL is an open-source library designed for the study of autonomous and 
communicative agents. We believe that studying these agents on a large scale 
offers valuable insights into their behaviors, capabilities, and potential 
risks. To facilitate research in this field, we implement and support various 
types of agents, tasks, prompts, models, and simulated environments.

**We are** always looking for more **contributors** and **collaborators**.  
Contact us to join forces via [Slack](https://join.slack.com/t/camel-kwr1314/shared_invite/zt-1vy8u9lbo-ZQmhIAyWSEfSwLCl2r2eKA)
 or [Discord](https://discord.gg/CNcNpquyDc)...
```

### 4.1.2.7 Jina_url Reader 

JinaURL Reader 是 Jina AI 的 URL 读取服务的 Python 客户端，经过优化，可从 URL 提供更清晰、对 LLM 可读的内容。该reader提供一定额度的免费调用次数。无需注册API也可使用。

```Python
from camel.loaders import JinaURLReader
from camel.types.enums import JinaReturnFormat

jina_reader = JinaURLReader(return_format=JinaReturnFormat.MARKDOWN)
response = jina_reader.read_content("https://www.datawhale.cn/home")

print(response)

>>>
Datawhale-学用AI，从此开始
===============  

![Image 1: logo](https://www.datawhale.cn/assets/logo-vAxrscYT.png)

[HOME首页](https://www.datawhale.cn/home)[OPEN 1+XAI 通识课](https://www.datawhale.cn/open-ai)[ACTIVITY活动](https://www.datawhale.cn/activity)[COURSE课程](https://www.datawhale.cn/learn)[CERTIFICATION认证](https://www.datawhale.cn/cert)[NEWS资讯](https://www.datawhale.cn/article)

![Image 2: wechat](blob:https://www.datawhale.cn/cfd0357cb7301be8879b48a64347d08f)![Image 3: wechat](https://www.datawhale.cn/assets/wechat-qrcode-CPBf96kV.png)

[![Image 4: github](blob:https://www.datawhale.cn/4d659f53c87d622c9cafa1b45920725f)](https://github.com/datawhalechina)

登录

![Image 5](https://www.datawhale.cn/assets/homebanner-left-DQp9I1cY.png)

Datawhale for the learner

![Image 6](https://www.datawhale.cn/assets/banner-title-CqrNZXqM.png)

Datawhale通过开源学习模式，助力AI学习者与知识连接，与人连接，与场景连接，推动AI人才培养。

![Image 7](https://www.datawhale.cn/assets/homebanner-swiper1-CnhP9rkt.png)

![Image 8: logo](blob:https://www.datawhale.cn/7dd095def689b2660c34f51de0662bf6)
...

社交媒体[GITHUB](https://github.com/datawhalechina) [B站](https://space.bilibili.com/431850986) [CSDN](https://blog.csdn.net/Datawhale)

[![Image 30](blob:https://www.datawhale.cn/a1d2760e5d7b70d1dbb76b573944cb7f) 我要反馈](https://jinshuju.net/f/gtuc5x)
Output is truncated. View as a scrollable element or open in a text editor. Adjust cell output settings...
```

## 4.1.3 Embeddings

### 4.1.3.1 基本概念

为不同类型的数据（文本、图像、视频）创建嵌入的过程，是将这些输入转化为机器能够理解和高效处理的数值形式。每种嵌入都专注于捕获其对应数据类型的核心特征。

### 4.1.3.2 文本嵌入

文本嵌入（Text Embeddings）将文本数据转换为数值向量，每个向量代表文本的语义含义，使我们能够基于意义而非文本的原始形式处理和比较文本。

### 4.1.3.3 嵌入技术

#### 4.1.3.3.1 OpenAI Embedding

- 使用大规模语言模型（LLM）生成嵌入，能够理解语言中的复杂语境和语义细节。
- 例如，`text-embedding-3-small` 模型生成 1536 维嵌入向量。

#### 4.1.3.3.2 SentenceTransformerEncoder

- 专为生成句子级别的嵌入设计，通常基于 BERT 等模型。
- 强调对句子语义的捕获，适合文本比较或语义搜索任务。
**示例：语义比较**
**句子 1**: “A young boy is playing soccer in a park.” **句子 2**: “A child is kicking a football on a playground.”
尽管两句话用词不同，但它们表达的语义非常相似。
文本嵌入模型会将这些句子转换为高维向量，例如 1536 维。如果我们比较这两个向量，计算出的相似度值（如余弦相似度）会较高，表明它们具有相近的语义。

### 4.1.3.4 语义处理的意义

1. **语义相似性**: 嵌入捕获了“孩子在户外踢球”的共同概念，而不是简单地依赖词语的字面匹配。
2. **应用场景**:
    1. **信息检索**: 根据语义找到相关内容，而非精确关键词匹配。
    2. **问答系统**: 理解用户提问的核心含义并生成精准答案。
    3. **文本聚类与分类**: 根据嵌入向量的分布，聚类相似语义的文本。

通过文本嵌入，机器不仅可以理解语言表面的表达，还能更深层次地处理和分析其语义关联，使语义搜索、文本匹配等任务更为智能和高效。

### 4.1.3.5 图像嵌入

图像嵌入是一种将图片转化为数值向量的技术，这些向量能够表示图像中的关键特征，比如形状、颜色、纹理和空间层次。通过这种方式，机器可以理解图像的核心内容，并以此完成分类、检索和相似性比较等任务。

举个例子，当你将一张猫的图片输入模型时，模型会分析图片中的视觉特征，比如猫耳朵的形状、毛发的纹理等。最后，这些特征会被压缩为一个高维向量，这个向量就浓缩了图片的核心信息，既能让模型识别这是猫的图片，也能与其他图像进行对比，区分它与狗或其他动物的差异。

图像嵌入有很多应用场景。比如，在图像分类中，模型可以根据嵌入向量给图片打标签，识别出它是一只猫还是一辆车。在相似性比较中，嵌入向量可以用来衡量两张图片的相似程度，常见于推荐系统中，比如推荐风格相似的照片。还有图像检索，用户上传一张图片后，系统通过嵌入向量找到数据库中最相似的图片，像以图搜图这样的功能。

实现图像嵌入通常依赖卷积神经网络（CNN），比如 ResNet 或 EfficientNet 这样的模型。这些模型经过大量数据的训练，能够提取图像的高层次特征。此外，随着技术的进步，像 Vision Transformer 这样的新模型也被用于更复杂的图像理解任务。

通过图像嵌入技术，机器能够从简单的像素点处理，进化到真正理解图像内容，这也是现代计算机视觉任务的核心方法之一。

### 4.1.3.6 动手实践

如何使用不同嵌入方法的示例代码，帮助你快速生成文本和图像的嵌入向量。

1. OpenAIEmbedding
    

用于生成文本嵌入，基于 OpenAI 的模型(需要OPENAI_API_KEY)。

```Python
from camel.embeddings import OpenAIEmbedding
from camel.types import EmbeddingModelType

# 初始化 OpenAI 嵌入模型
openai_embedding = OpenAIEmbedding(model_type=EmbeddingModelType.TEXT_EMBEDDING_3_SMALL)

# 为一组文本生成嵌入向量
embeddings = openai_embedding.embed_list(["Hello, world!", "Another example"])
```

2. `MistralEmbedding`
    

基于 Mistral 模型的嵌入方法(需要MISTRAL_API_KEY)。

```Python
from camel.embeddings import MistralEmbedding
from camel.types import EmbeddingModelType

# 初始化 Mistral 嵌入模型
mistral_embedding = MistralEmbedding(model_type=EmbeddingModelType.MISTRAL_EMBED)

# 为一组文本生成嵌入向量
embeddings = mistral_embedding.embed_list(["Hello, world!", "Another example"])
```

3. SentenceTransformerEncoder
    

基于 Sentence Transformer 的文本嵌入方法，适用于高效语义表示(使用本地embedding模型，如果没有会自动下载)。

```Python
from camel.embeddings import SentenceTransformerEncoder

# 初始化 Sentence Transformer 编码器
sentence_encoder = SentenceTransformerEncoder(model_name='intfloat/e5-large-v2')

# 为一组文本生成嵌入向量
embeddings = sentence_encoder.embed_list(["Hello, world!", "Another example"])

print(embeddings)
```


![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch4/04.png)

4. VisionLanguageEmbedding
    

VisionLanguageEmbedding 是一个基于多模态模型（如 CLIP）的嵌入生成类，能够同时处理图像和文本输入，生成对应的嵌入向量。，默认使用本地的openai/clip-vit-base-patch32模型（如果没有会自动下载）。

```Python
from camel.embeddings import VisionLanguageEmbedding
from PIL import Image
import requests

# 初始化视觉语言嵌入模型
vlm_embedding = VisionLanguageEmbedding()

# 下载测试图像
url = "http://images.cocodataset.org/val2017/000000039769.jpg"
image = Image.open(requests.get(url, stream=True).raw)
test_images = [image, image]

# 为一组图像生成嵌入向量
embeddings = vlm_embedding.embed_list(test_images)

print(embeddings)
```


![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch4/05.png)

## 4.1.4 Storages

### 4.1.4.1 基本概念

Storage模块在CAMEL框架中负责数据的存储与管理，是一个功能全面的框架，提供了统一的接口和数据结构，支持键值存储和向量存储等多种类型的数据存储机制。通过抽象基类与具体实现的结合，Storage模块能够高效地处理数据的读取、写入和检索操作，为RAG应用的实现提供了坚实的基础。

### 4.1.4.2 键值存储

**`BaseKeyValueStorage`**

**目的**: 作为创建各种键值存储系统的基础抽象类。

**功能**:

- 标准化数据记录的保存、加载和清除操作。
    
- 主要通过 Python 字典进行接口交互。
    

**应用场景**:

- JSON 文件存储
    
- NoSQL 数据库（如 MongoDB 和 Redis）
    
- Python 内存中的字典存储

**`InMemoryKeyValueStorage`**

**描述**: 基于 `BaseKeyValueStorage` 的具体实现，使用内存中的列表存储数据。

**特点**:

- 适用于临时存储，数据为易失性，程序终止后即丢失。
    

**功能**:

- 实现了在内存中保存、加载和清除记录的方法。
    
- 非常适合开发和测试场景，无需持久化存储需求。
    

  

**向量存储**

向量存储（Vector Store）用于存储高维度的向量数据，如文本或图像的嵌入表示。它支持高效的相似度计算和最近邻搜索，是RAG应用中检索相关信息的核心组件。向量存储的特点包括：

- **高性能**：支持大规模数据的快速检索
    
- **可扩展性**：适应不同规模的数据量
    
- **灵活性**：支持多种相似度度量方式

**`BaseVectorStorage`**

**目的**: 设计为扩展特定向量存储实现的抽象基类。

**特点**:

- 支持多种操作，如添加、删除向量，查询相似向量，以及维护向量数据库的状态。
    
- 提供灵活性，可指定向量维度、集合名称、距离度量等参数。
    

**功能**:

- 为构建多样化的向量存储解决方案提供基础架构。
    

**`MilvusStorage`**

**描述**: 基于 `BaseVectorStorage` 的具体实现，专为与 Milvus 交互而设计的存储方案。

**特点**:

- 针对 Milvus（一个云原生向量搜索引擎）进行优化，支持高效的大规模向量检索和管理操作。
    

Reference: [Milvus](https://milvus.io/docs/overview.md/)

  

**`QdrantStorage`**

**描述**: 基于 `BaseVectorStorage` 的具体实现，专为与 Qdrant 交互而设计。

**特点**:

- 针对 Qdrant 向量搜索引擎进行优化。
    
- 提供高效的向量存储、管理和查询功能，支持大规模近似最近邻（ANN）搜索。
    

**功能**:

- 实现向量的添加、删除、相似度查询等核心操作。
    
- 支持自定义向量维度、集合名称、距离度量（如欧几里得距离、余弦相似度等）。
    
- 与 Qdrant 的 API 无缝集成，适用于高性能向量搜索场景。
    

**适用场景**:

- 推荐系统、自然语言处理（NLP）嵌入查询、多媒体检索（图像、音频、视频）等需要高效向量搜索的应用场景。
    

Reference: [Qdrant](https://qdrant.tech/)


**图存储**

**`BaseGraphStorage`**

**目的**: 设计为扩展特定图存储实现的抽象基类。

**特点**:

- 支持多种操作，包括：
    
    - `get_client`: 获取图存储的客户端连接。
        
    - `get_schema`: 获取当前的图存储模式信息。
        
    - `get_structured_schema`: 获取结构化的模式表示。
        
    - `refresh_schema`: 刷新图存储的模式。
        
    - `add_triplet`: 添加三元组（节点及边的表示）。
        
    - `delete_triplet`: 删除三元组。
        
    - `query`: 执行图查询操作。
        

**功能**:

- 为各种图存储解决方案提供基础架构，便于构建定制化图存储实现。
    

**`NebulaGraph`**

**描述**: 基于 `BaseGraphStorage` 的具体实现，专为与 NebulaGraph 交互而设计。

**特点**:

- 面向 NebulaGraph 的优化实现，支持其分布式、高扩展性及高速图数据操作的特性。
    
- 提供了对 NebulaGraph API 的无缝集成，用于高效处理图形数据的存储与查询。
    

**功能**:

- 实现了 `BaseGraphStorage` 的所有核心方法，支持快速执行分布式图数据的增删查改操作。
    
- 支持复杂图查询语句，用于大规模图数据的结构化分析和推理。
    

**适用场景**:

- 推荐系统、知识图谱、社交网络分析、路径优化及大规模图数据挖掘等需要高性能图存储和查询的场景。
    

Reference: [NebulaGraph](https://www.nebula-graph.io/)

  

**`Neo4jGraph`**

**描述**: 基于 `BaseGraphStorage` 的具体实现，专为与 Neo4j 交互而设计，Neo4j 是业内最受信赖的图数据库之一。

**特点**:

- 面向 Neo4j 的优化实现，充分利用其强大的关系建模能力和高效的图查询功能。
    
- 支持复杂的图形操作和查询语句，提供强大的可视化和分析功能。
    

**功能**:

- 实现 `BaseGraphStorage` 的所有核心方法，包括：
    
    - `get_client`: 获取连接到 Neo4j 的客户端实例。
        
    - `get_schema` 和 `refresh_schema`: 管理 Neo4j 图数据库的模式。
        
    - `add_triplet` 和 `delete_triplet`: 实现节点和关系的添加与删除。
        
    - `query`: 执行基于 Cypher 的图查询操作。
        

**适用场景**:

- 知识图谱、社交网络分析、推荐系统、诈骗检测、供应链管理及其他需要强关系建模的应用场景。
    

**优势**:

- 凭借 Neo4j 的成熟生态系统和广泛支持，`Neo4jGraph` 提供了一种稳定、高性能的解决方案，用于高效存储和处理复杂的图数据。
    

Reference: [Neo4jGraph](https://neo4j.com/)


## 4.1.5 Retrievers

### 4.1.5.1 基本概念

Retrievers 模块可以理解为一个搜索引擎，专门用于在大量文本中高效查找特定信息。它的功能就像一位熟练的图书管理员，帮助你快速找到需要的主题或关键词，无论是基于语义还是关键字。

Retrievers 模块支持两种主要的检索方式：向量检索和关键词检索。

向量检索器（Vector Retriever）基于向量表示技术，将文本、图像等数据转化为高维向量，通过嵌入模型生成数学表示并存储在向量存储系统中。当用户输入查询时，嵌入模型会将其转换为向量，在存储系统中寻找最接近的匹配向量。这种方式擅长处理语义搜索，能够理解自然语言的模糊关系，常应用于推荐系统、语义查询和跨模态搜索等场景。

关键词检索器（Keyword Retriever）则更加直接，通过对文档进行预处理（如分词、建立关键词索引），解析用户的查询关键词并匹配相应的文档内容。它依赖于关键词的精确匹配，适合快速查找特定术语或短语。

向量检索器偏向语义层面的理解，适合模糊查询和深度语义挖掘；而关键词检索器则注重精确性，适合快速直接的检索需求。两者结合使用，可以在不同场景中提供高效的解决方案，是知识管理、问答系统和检索增强生成（RAG）任务的重要工具。

### 4.1.5.2 动手实践

#### 4.1.5.2.1 向量检索

初始化 VectorRetriever

我们首先需要初始化 `VectorRetriever`。可以选择传入一个嵌入模型，如果不提供嵌入模型，默认会使用 `OpenAIEmbedding`。

```Python
from camel.embeddings import SentenceTransformerEncoder
from camel.retrievers import VectorRetriever

embedding_model=SentenceTransformerEncoder(model_name='intfloat/e5-large-v2')
# 初始化 VectorRetriever
vr = VectorRetriever(embedding_model= embedding_model)
```

嵌入并存储数据

在执行检索之前，需要准备数据并将其存储在向量存储中。`process` 方法会处理输入内容（可以是文件或 URL），将内容划分为小块，并将这些小块的嵌入存储在指定的向量存储中。

```Python
# 指定内容来源路径，可以是文件路径或 URL
content_input_path = "https://www.camel-ai.org/"

# 创建或初始化向量存储（例如 QdrantStorage）
from camel.storages.vectordb_storages import QdrantStorage

vector_storage = QdrantStorage(
    vector_dim=embedding_model.get_output_dim(),  # 嵌入向量的维度
    collection_name="my first collection",          # 向量存储的集合名称
    path="storage_customized_run",                  # 向量存储的位置
)

# 将内容嵌入并存储到向量存储中
vr.process(content_input_path, chunk_type="chunk_by_title", vector_storage=vector_storage)
```

执行查询

将数据存储后，可以通过查询字符串来检索相关信息。`query` 方法会根据输入的查询语句，从存储中检索最匹配的信息。

```Python
# 指定查询字符串
query = "What is CAMEL"

# 执行查询并检索结果
results = vr.query(query)

# 打印检索结果
print(results)
```

**示例输出**：

#### 4.1.5.2.2  自动化检索

**AutoRetriever** 方法进一步简化了检索流程，它自动处理嵌入、存储数据以及执行查询的任务，非常适合需要处理多个内容输入路径的场景。

```Python
from camel.retrievers import AutoRetriever
from camel.types import StorageType
from camel.embeddings import SentenceTransformerEncoder

embedding_model = SentenceTransformerEncoder(model_name='intfloat/e5-large-v2')

# 初始化 AutoRetriever
ar = AutoRetriever(
    vector_storage_local_path="retrievers",  # 向量存储本地路径
	storage_type=StorageType.QDRANT,      # 使用 Qdrant 作为存储类型
	embedding_model=embedding_model   # 默认使用 openai 的，因为我没有 key，使用本地的 Embedding
)

# 使用 Auto Retriever 执行嵌入、存储和查询
retrieved_info = ar.run_vector_retriever(
    contents=[
        "https://www.camel-ai.org/",  # 示例 URL
    ],
    query="What is CAMEL-AI",         # 查询字符串
    return_detailed_info=True         # 是否返回详细信息，包括元数据
)

# 打印检索结果
print(retrieved_info)
```

**输出示例**：

![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch4/06.png)



**内容输入路径**：`contents` 可以是文件路径或 URL，支持多个输入。**查询字符串**：`query` 定义了检索目标，AutoRetriever 将根据该字符串搜索相关内容。**返回详细信息**：设置 `return_detailed_info=True` 可返回包括元数据在内的详细检索信息。

# 4.2 向量数据库介绍

向量数据库（Vector Database）是一种专门用于存储和检索高维向量数据的数据库系统。 在现代人工智能和机器学习应用中，数据（如文本、图像、音频等）常被转换为高维向量，以捕捉其语义或特征。 向量数据库通过高效的相似度搜索算法，能够快速检索与查询向量最相似的向量集合。

**主要功能：**

- **向量存储**： 支持存储大量高维向量数据，通常还关联其他元数据。
    
- **相似度搜索**： 实现高效的近似最近邻（Approximate Nearest Neighbor，ANN）搜索，快速找到与查询向量最相似的向量。
    
- **扩展性**： 设计用于处理大规模数据，支持水平扩展以满足增长的存储和计算需求。
    

**常见应用：**

- **推荐系统**： 根据用户行为或偏好，检索相似产品或内容进行推荐。
    
- **图像和视频搜索**： 通过内容检索相似的图像或视频。
    
- **自然语言处理**： 在嵌入空间中查找语义相似的文本或词语。
    

**实现技术：**

向量数据库通常采用多种算法和数据结构来实现高效的相似度搜索，包括：

- **HNSW（Hierarchical Navigable Small World）图**： 一种基于图的近似最近邻搜索算法，具有高查询效率和准确性。
    
- **局部敏感哈希（Locality-Sensitive Hashing，LSH）**： 通过哈希函数将相似的向量映射到相同的桶中，实现快速检索。
    
- **产品量化（Product Quantization，PQ）**： 将向量分解为子空间并量化，以减少存储和计算成本。
    

**常见的向量数据库系统：**

- **Milvus**： 开源的向量数据库，支持亿级向量的高效存储和检索。
    
- **Pinecone**： 提供向量数据库即服务，简化向量数据的管理和查询。
    
- **Weaviate**： 开源的向量搜索引擎，支持多种数据模式和扩展。
    

在 CAMEL 框架中，`camel.storages.vectordb_storages` 包提供了与向量数据库交互的功能模块，包含以下子模块：

- **`base`** **模块**： 定义了向量存储的基础类和接口，包括 `BaseVectorStorage`、`VectorDBQuery`、`VectorDBQueryResult` 等。
    
- **`milvus`** **模块**： 提供了与 Milvus 数据库交互的具体实现，如 `MilvusStorage` 类。
    
- **`qdrant`** **模块**： 提供了与 Qdrant 数据库交互的实现，如 `QdrantStorage` 类。
    
- **`weaviate`** **模块**： 提供了与 Weaviate 数据库交互的实现，如 `WeaviateStorage` 类。
    

这些模块的设计使得 CAMEL 框架能够灵活地与不同的向量数据库集成，满足多样化的应用需求。

# 4.3 搭建知识库

## 4.3.1 Embedding 模型选择

在搭建知识库时，常用的embedding model可选择：

- **Embedding API**：如OpenAI，Cohere，Mistral等的API服务，适用于项目或工程中需要方便直接的使用嵌入且不介意数据隐私的情况
    
- **Open** **Embedding** **Model**：适用于对数据隐私有要求或需要自定义模型本地部署的情况
    

以上两者的区别可以等价的理解成大语言模型API和开源本地LLM的区别。

在[HuggingFace的排行榜](https://huggingface.co/spaces/mteb/leaderboard)上可以看到各种各样开源好用的embedding模型。在具体研究和工程问题的选择中，其实没有一个明确的好坏评价标准，适合自己的数据处理场景才是最好的。一个常见的方法是构造自己应用场景的专有评测集，然后分别尝试，量化的方式来评估分数最后选择。

## 4.3.2 数据预处理

**数据预处理至关重要！**
数据处理的常用手段包含格式统一转换和数据清洗
数据读取 → 数据格式转换 → 数据清洗

- **数据****读取**：从文件、数据库或API获取原始数据
- **数据格式转换**：将多样的数据统一转换成方便模型处理的格式（常用的为Markdown format）
- **数据清洗**：去除噪声、纠正错误、信息筛选等

# 4.4 构建 RAG 应用

![](https://fmhw1n4zpn.feishu.cn/space/api/box/stream/download/asynccode/?code=OGExYTgyY2UyNGM4NzBjN2UwMTE4NGQ3Y2YwMmVkNWVfWkc2RGpWSFA3TFlzTlV3Mm9NekE3dFM0cmp4RFdLdjlfVG9rZW46STZSeGJLOTFib0dtR0F4UlJVYmNtcUxabmRmXzE3NDAzMTY3MzQ6MTc0MDMyMDMzNF9WNA)

## 4.4.1 Basic RAG

CAMEL中对于Retrieval这一过程的功能实现在 `camel.retrievers` 中，具体参考https://docs.camel-ai.org/key_modules/retrievers.html

根据匹配标准和算法的不同，常用的retriever大致可以分成两类，基于向量的稠密检索和基于关键词的稀疏检索，分别对应`camel.retrievers` 中的 `VectorRetriever` 和 `BM25Retriever`

```Python
from camel.retrievers import VectorRetriever
from camel.retrievers import BM25Retriever

embedding_model=SentenceTransformerEncoder(model_name='intfloat/e5-large-v2')
vr = VectorRetriever(embedding_model=embedding_model) #基于向量的稠密检索
br = BM25Retriever() #基于关键词的稀疏检索
```

`VectorRetriever`，向量检索器利用数据的向量表示，将数据（如文本、图像或其他形式的信息）转换为高维空间中的数值向量。

以下是向量检索的工作流描述：

- **分块**：对于大型文档或其他形式的数据信息而言，需要按一定的划分规则将其分解为较小的块
    
- **嵌入**：对于每一个分块，使用嵌入模型将文本转换为高维的向量形式。
    
- **存储**：这些得到的向量会被存储在数据库中。
    
- **检索**：当提出问题或进行查询时，嵌入模型会将问题转换为向量，然后在此向量数据库中搜索相似度高的匹配向量（这里一般会用余弦相似度来计算两个向量之间的距离），从而返回最相关的信息片段。
    

`BM25Retriever`，关键词检索器从结果而言是一样的，只不过是从更加稀疏的关键词的维度来对文本进行召回。通过关键词匹配的算法获取相似度高的文本片段，尽可能筛选出最相关的信息片段。


**读取示例数据：**

这里我们首先下载一篇CAMEL的论文作为文本示例，该PDF就是我们的原始文件

```Python
import os
import requests

os.makedirs('local_data', exist_ok=True)

url = "https://arxiv.org/pdf/2303.17760.pdf"
response = requests.get(url)
with open('local_data/camel_paper.pdf', 'wb') as file:
    file.write(response.content)
```

**实例化Embedding Model：**

这里使用 `VectorRetriever`，使用本地模型作为嵌入模型。

```Python
from camel.embeddings import SentenceTransformerEncoder
from camel.retrievers import VectorRetriever

embedding_model=SentenceTransformerEncoder(model_name='intfloat/e5-large-v2')
# 初始化VectorRetriever实例并使用本地模型作为嵌入模型
vr = VectorRetriever(embedding_model= embedding_model)
```

**向量嵌入和存储数据：**

接下来，我们将原始的文档读取，分块并且通过embedding模型生成向量表示和索引并将其存储在专门用来存储向量数据的向量数据库，VectorDB中。CAMEL框架中的 `process` 函数其本质上就是将**文件读取、切块、嵌入并储存**这个固定的处理流程统一封装成了一个方法，使得开发者更加方便快速的搭建RAG应用。

```Python
# 创建并初始化一个向量数据库 (以QdrantStorage为例)
from camel.storages.vectordb_storages import QdrantStorage

vector_storage = QdrantStorage(
    vector_dim=embedding_model.get_output_dim(),
    collection="demo_collection",
    path="storage_customized_run",
    collection_name="论文"
)

# 将文件读取、切块、嵌入并储存在向量数据库中，这大概需要1-2分钟
vr.process(
    content="local_data/camel_paper.pdf", 
    storage=vector_storage
)
```

这里如果出现`UserWarning: Failed to partition the file: local_data/camel_paper.pdf`

`warnings.warn(f"Failed to partition the file: {input_path}")`需要补充这个环境：

**Windows**

```Python
pip install python-magic-bin
```

**Mac和Linux**

```Python
pip install python-magic
#brew install libmagic#Mac需要额外配置
```

**执行检索，查看效果：**

完成向量数据库的构建和存储后，就可以根据问题来进行检索。这里调用 `query` 方法执行查询

```Python
# 设定一个查询语句
query = "CAMEL是什么"

# 执行查询并获取结果
results = vr.query(query=query, top_k=1)
print(results)
```

这里的参数`top_k=1`是指定检索器返回最相关的文本内容，同时还有一个相似度阈值参数`similarity_threshold`，其值介于0到1之间，默认值是`0.75`，从而确保检索到的内容的相关程度，可以根据自己应用场景的实际需求更改 `top_k 或 similarity_threshold` 值。

```python
import os
import requests

os.makedirs('local_data', exist_ok=True)

url = "https://arxiv.org/pdf/2303.17760.pdf"
response = requests.get(url)
with open('local_data/camel_paper.pdf', 'wb') as file:
	file.write(response.content)

from camel.embeddings import SentenceTransformerEncoder
from camel.retrievers import VectorRetriever

embedding_model=SentenceTransformerEncoder(model_name='intfloat/e5-large-v2',device='cpu')

# 初始化VectorRetriever实例并使用本地模型作为嵌入模型

vr = VectorRetriever(embedding_model= embedding_model)

# 创建并初始化一个向量数据库 (以QdrantStorage为例)

from camel.storages.vectordb_storages import QdrantStorage

vector_storage = QdrantStorage(
	vector_dim=embedding_model.get_output_dim(),
	collection="demo_collection",
	path="storage_customized_run",
	collection_name="论文"
)

# 将文件读取、切块、嵌入并储存在向量数据库中，这大概需要1-2分钟
vr.process(
	content="local_data/camel_paper.pdf",
	storage=vector_storage
)

# 设定一个查询语句
query = "CAMEL是什么"

# 执行查询并获取结果
results = vr.query(query=query, top_k=1)
print(results)
```

当显存不够是，建议使用 cpu 做 Embedding，embedding_model=SentenceTransformerEncoder(model_name='intfloat/e5-large-v2',device='cpu')。默认不加 device 是用 gpu。

`"What is CAMEL"`得到回复为

```Markdown
[{'similarity score': '0.8193796123510835', 'content path': 'local_data/camel_paper.pdf', 'metadata': {'filetype': 'application/pdf', 'languages': ['eng'], 'page_number': 1}, 'extra_info': {}, 'text': '3 2 0 2\n\nv o N 2\n\n] I\n\nA . s c [\n\n2 v 0 6 7 7 1 . 3 0 3 2 : v i X r a\n\nCAMEL: Communicative Agents for “Mind” Exploration of Large Language Model Society https://www.camel-ai.org\n\nGuohao Li∗ Hasan Abed Al Kader Hammoud*\n\nHani Itani*\n\nDmitrii Khizbullin\n\nBernard Ghanem\n\nKing Abdullah University of Science and Technology (KAUST)\n\nAbstract'}]
```


![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch4/07.png)


返回的字典包括：

- `similarity score` 相似性分数
    
- `content path` 内容路径
    
- `metadata` 元数据
    
- `text` 文本


当然，如果在实际应用中我们往往只关心模型的文本回复部分，我们可以在字典中取出`text`的值。

```Python
print(results[0]["text"])
```

我们再尝试一个与论文内容无关的提问`"Compared with dumpling and rice, which should I take for dinner?"`：

```Python
retrieved_info_irrevelant = vr.query(
    query="Compared with dumpling and rice, which should I take for dinner?",
    top_k=1,
    similarity_threshold=0.8
)

print(retrieved_info_irrevelant)
```

```Markdown
[{'text': 'No suitable information retrieved from local_data/camel paper.pdf with similarity_threshold = 0.75.'}]
```

我们可以看到在相似度阈值为0.8的情况下，检索器没有找到论文中与提问有关内容，这和我们的预期是十分符合的。

到目前为止，整个RAG的流程还没结束，因为我们实际上目前为止只是把最相关的内容检索了出来，还差最后一步，结合大语言模型的生成。

```python
from camel.agents import ChatAgent
from camel.models import ModelFactory
from camel.types import ModelPlatformType

from dotenv import load_dotenv
import os
load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

from camel.embeddings import SentenceTransformerEncoder
from camel.retrievers import VectorRetriever

embedding_model=SentenceTransformerEncoder(model_name='intfloat/e5-large-v2',device='cpu')


# 初始化VectorRetriever实例并使用本地模型作为嵌入模型
vr = VectorRetriever(embedding_model= embedding_model)

# 创建并初始化一个向量数据库 (以QdrantStorage为例)
from camel.storages.vectordb_storages import QdrantStorage

vector_storage = QdrantStorage(
	vector_dim=embedding_model.get_output_dim(),
	collection="demo_collection",
	path="storage_customized_run",
	collection_name="论文"
)

  

# 将文件读取、切块、嵌入并储存在向量数据库中，这大概需要1-2分钟
vr.process(
	content="local_data/camel_paper.pdf",
	storage=vector_storage
)

retrieved_info = vr.query(
	query="what is roleplaying?",
	top_k=1,
)

  

assistant_sys_msg = """

你是一个帮助回答问题的助手，

我会给你原始查询和检索到的上下文，

根据检索到的上下文回答原始查询，

如果你无法回答问题就说我不知道。

"""

  

model = ModelFactory.create(
	model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
	model_type="Qwen/Qwen2.5-72B-Instruct",
	url='https://api-inference.modelscope.cn/v1/',
	api_key=api_key
)

  

user_msg = retrieved_info[0]['text']
print(user_msg + '\n')

agent = ChatAgent(assistant_sys_msg,model=model)

# 使用step方法获得最终的检索增强生成的回复并打印
assistant_response = agent.step(user_msg)
print(assistant_response.msg.content)

from camel.agents import ChatAgent
from camel.messages import BaseMessage
from camel.types import RoleType
from camel.retrievers import AutoRetriever
from camel.types import StorageType

def single_agent(query: str) ->str :

# 设置agent角色
assistant_sys_msg = """你是一个帮助回答问题的助手，

我会给你原始查询和检索到的上下文，

根据检索到的上下文回答原始查询，

如果你无法回答问题就说我不知道。"""

  

# 添加自动检索器

auto_retriever = AutoRetriever(
	vector_storage_local_path="local_data2/",
	storage_type=StorageType.QDRANT,
	embedding_model=embedding_model
)

  

# 运行向量检索器
retrieved_info = auto_retriever.run_vector_retriever(
	query=query,
	contents=[
		"local_data/camel_paper.pdf", # 示例本地路径
		"https://github.com/camel-ai/camel/wiki/Contributing-Guidlines", # 示例url
	],
	top_k=1,
	return_detailed_info=False,
	similarity_threshold=0.5
)  

# 将检索到的信息传递给agent
user_msg = str(retrieved_info)
agent = ChatAgent(assistant_sys_msg,model =model)

# 获取响应
assistant_response = agent.step(user_msg)
return assistant_response.msg.content

print(single_agent("如果我对贡献CAMEL项目感兴趣，我应该怎么做？"))
print(single_agent("什么是RolePlaying?"))
```


![](https://github.com/SunXiaoXiang/camelAgentTutorial/blob/main/imgs/ch4/08.png)


## 4.4.2 Rewriting

  

![](https://fmhw1n4zpn.feishu.cn/space/api/box/stream/download/asynccode/?code=NTVlYjQ5Yjg2OTU3OWI3YjIwMGYyZTgwNzIwNDU5YWFfMlVDOGJ0Ym5YRTNOdElTdDI4dlBoUjJtV3puUU5CaVdfVG9rZW46TUc4UGJOWVBSb3RNT0F4RmZpV2NhRHJIbkhmXzE3NDAzMjU3ODE6MTc0MDMyOTM4MV9WNA)

在实际的应用中，很多时候我们可能会发现，用户的提问是不一定准确的，比如存在错别字，语义顺序颠倒等情况，甚至有时候用户对于自己的Query究竟要如何表达也是模糊不清的，而阅读并实践了上一章节的读者可能会有一个直观的感受，就是Query不仅会作用在检索的部分，还会作用在最后生成回复的部分，简而言之，Query的质量可能会极大程度地影响整个RAG系统的表现和性能。

因此在这里，我们尝试加入一个对于初始Query的改写或者澄清模块，又称为 `Rewriting` ，来尽可能提高Query的质量或增强之后RAG环节的质量。

我们不妨针对之前的分析来思考一下如何进行改写才能缓解之前提到的问题。

- **错字****校正**：修正用户输入中可能存在的错别字的情况
    
- **句式调整**：重构Query来使得句子表达更加通顺严谨
    

对于这两个常规问题，我们可以使用LLM自我调整，通过提示词工程的方式令其自我优化提示词。

```Python
original_query = "我盖如何解决CAMEL中文档冲服的问题问题呢，几个版本的文档可能存在代码结构的冲突"
sys_msg = '你是RAG模块中的Rewriting助手，目的是理解用户的提问，并且重新组织和优化用户的提问表达，修正用户输入中可能存在的错别字的情况并重构提问来使得句子表达更加通顺严谨'
from camel.models import ModelFactory
from camel.types import ModelPlatformType, ModelType
from camel.configs import ChatGPTConfig
from camel.agents import ChatAgent

from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv('QWEN_API_KEY')

# 定义模型
model = ModelFactory.create(
        model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
        model_type="Qwen/Qwen2.5-72B-Instruct",
        url='https://api-inference.modelscope.cn/v1/',
        api_key=api_key
    )
agent = ChatAgent(system_message=sys_msg, model=model)
# 定义Rewriting任务
usr_msg = f'用户的原始提问如下：{original_query}，请优化重写并直接输出新的Query。新的Query: ' 
response = agent.step(usr_msg)
print(response.msgs[0].content)
```

这里优化的轮数取决于需求，你可以让LLM不断优化，直到满足你的预期为止。

此外，Rewriting模块还存在很多其他优化技巧，比如：

- 子问题策略
    

也称为子查询，是一种用于生成子问题的技术。其核心思想是在问答过程中生成并提出与主问题相关的子问题，以便更好地理解和回答主问题。这些子问题通常更具体，可以帮助系统更深入地理解主问题，从而提高检索准确性和提供正确的答案。

![](https://fmhw1n4zpn.feishu.cn/space/api/box/stream/download/asynccode/?code=MjNlMDYzYmIzYmI1ZGE1YmViZTM3NDM2MDJmOGQ3MzhfZTE4RUlrVnJzTGVzMWd3UTh6ZnltRVJNa3BTQUloY0ZfVG9rZW46VGVDU2IyRTB6b2dvS2t4ck5KOWN0WHJkbkg2XzE3NDAzMjU4Mjk6MTc0MDMyOTQyOV9WNA)

  

- HyDE 查询转换
    

论文**「Precise Zero-Shot Dense Retrieval without Relevance Labels」** 提出了一种名为假设文档嵌入 (HyDE) 的方法。HyDE (Hypothetical Document Embeddings) 的本质是使用 LLM 为用户查询生成假设文档。这些文档是根据 LLM 本身的知识生成的，可能包含错误或不准确之处。但是，它们与 RAG 知识库中的文档相关联。然后，通过使用这些假设文档来检索具有相似向量的真实文档，从而提高检索的准确性。

![](https://fmhw1n4zpn.feishu.cn/space/api/box/stream/download/asynccode/?code=MGU5N2NjZTIyYWI5NzhlZjgxZDkwNWRkZDEwODU5ZDRfVThzOEY0bVE5Q3V2ajFFWk55blA1MEhBOFNjMHRrRDlfVG9rZW46Q2FRemI4RzJlb3VYSXF4YTlMSGNpMTlGbnEzXzE3NDAzMjU4Mjk6MTc0MDMyOTQyOV9WNA)

我们可以对比一下加入了Rewriting之后的回复生成效果和Basic RAG的结果

## 4.4.3 Rerank

可以通过向量和关键字等多种方式和不同的维度来进行检索，为了检索这一步结果的精确性和强相关性，我们往往会引入Rerank这一模块来对多路召回(多路指的是向量相似度，关键字匹配，基于规则的匹配，甚至结构化搜索等多种方式并行召回，往往召回的片段结果数量加起来比较多)的文档片段结果进行重排。因为数量越多，召回的内容相关度越可能存在问题，多数情况下score最高的片段相关度没问题，但是top2-5及往后的相关度就很随机了，这会对最终生成效果造成影响。

Rerank模块对初步检索结果重新排序可以简单概括为以下几步：

1. **初步检索**：获取（多路召回）初始文档片段
    
2. **特征计算**：评估每个文档的相关性
    
3. **重新排序**：根据特征得分排序
    
4. **选择最佳结果**：根据重排结果倒序排列，取前TOP-K个作为最终的最相关结果交给LLM生成回复
    

为了量化我们系统的有效性，我们主要依赖于两个被广泛接受的指标：**命中率(hit rate)** 和 **平均倒数排名(MRR)**。

**命中率(Hit Rate)：**

Hit rate计算在前k个检索文档中找到正确答案的查询比例。简单来说，它是关于我们的系统在前几次猜测中正确的频率。

**平均倒数排名(MRR)：**

对于每个查询，MRR通过查看排名最高的相关文档的排名来评估系统的准确性。具体来说，它是所有查询中这些秩的倒数的平均值。因此，如果第一个相关文档是顶部结果，则倒数排名为1; 如果是第二个，倒数是1/2，以此类推。

如果还没有太懂，不要紧，我们可以通过BAAI提供的Evaluation测评的结果来直观的理解，简单而言对于同一个embedding model，使用不同的rerank model，mrr和hit rate指标的分数越高，意味着效果越好！https://huggingface.co/BAAI/bge-reranker-v2-minicpm-layerwise

我们这里使用比较经典的RRF（Reciprocal Rank Fusion）算法来实现一个reranker。

倒数排序融合(RRF) 是一种将具有不同相关性指标的多个结果集组合成单个结果集的方法，不同的相关性指标也不必相互关联即可获得高质量的结果。该方法的优势在于不利用相关分数，而仅靠排名计算。

![](https://fmhw1n4zpn.feishu.cn/space/api/box/stream/download/asynccode/?code=OTcyZjViZWE0ZTE2YzIwZGYyYWFiN2I5ZjAwNTg0MDVfTVM2alpEczVMNVBFQk5xNGo4dTA0aUNXd2dHM3hUN2dfVG9rZW46U2RXaWJYZkp5b21IelV4Q25wWGNDbDlHblJlXzE3NDAzMjU4ODU6MTc0MDMyOTQ4NV9WNA)

```Python
from camel.embeddings import SentenceTransformerEncoder
from camel.retrievers import VectorRetriever, BM25Retriever
from camel.storages.vectordb_storages import QdrantStorage
from typing import List,Dict

def rrf(vector_results: List[Dict], text_results: List[Dict], k: int=10, m: int=60):
    """
    使用RRF算法对两组检索结果进行重排序
    
    params:
    vector_results (list): 向量召回的结果列表，每个元素是包含'text'的字典
    text_results (list): 文本召回的结果列表，每个元素是包含'text'的字典
    k(int): 排序后返回前k个
    m (int): 超参数
    
    return:
    重排序后的结果列表，每个元素是(文档内容, 融合分数)
    """
    doc_scores = {}
    
    # 遍历向量检索结果
    for rank, result in enumerate(vector_results):
        text = result['text']
        doc_scores[text] = doc_scores.get(text, 0) + 1 / (rank + m)
    
    # 遍历文本检索结果
    for rank, result in enumerate(text_results):
        text = result['text']
        doc_scores[text] = doc_scores.get(text, 0) + 1 / (rank + m)
    
    # 按融合分数排序并返回前k个结果
    sorted_results = sorted(doc_scores.items(), key=lambda x: x[1], reverse=True)[:k]
    return sorted_results

# 初始化检索器
embedding_model = SentenceTransformerEncoder(model_name='intfloat/e5-large-v2')
vector_storage = QdrantStorage(
    vector_dim=embedding_model.get_output_dim(),
    collection="demo_collection",
    path="storage_customized_run",
    collection_name="paper"
)

vr = VectorRetriever(embedding_model=embedding_model)
bm25r = BM25Retriever()

# 处理文档
content_path = "local_data/camel_paper.pdf"
vr.process(content=content_path, storage=vector_storage)
bm25r.process(content_input_path=content_path)

# 查询
query = "CAMEL是什么"
vector_results = vr.query(query=query, top_k=10)
bm25_results = bm25r.query(query=query, top_k=10)

# 融合排序
rrf_results = rrf(vector_results, bm25_results)
print(rrf_results)
```

我们可以进一步对比一下加入了ReRank之后的回复生成效果和Basic RAG的结果

作业1：思考CAMEL框架中是否集成了reranker，能够通过调用API或本地部署reranker模型来快速将rerank模块集成到RAG应用中

https://github.com/camel-ai/camel/blob/master/camel/retrievers/cohere_rerank_retriever.py

作业2：使用大语言模型和简单的提示词工程在CAMEL框架下实现一个ReRanker，达成重排的效果（灵感来自CAMEL Shanghai Hackathon韬子哥QAQ）

https://github.com/fengju0213/NavigatorAI/blob/main/2Travel_information_generation.py


# 4.5 RAG 应用的评估

## 4.5.1 如何评估一个 RAG 应用

评估RAG应用需要综合考虑：

- **检索性能**：检索的准确率和召回率
    

检索模块决定了从知识库中找到的文档质量，是RAG应用的基础。主要评估指标包括：

- 准确率（Precision）：检索结果中相关文档的比例。
    
- 召回率（Recall）：所有相关文档中被检索出的比例。
    
- F1值：准确率和召回率的调和平均值。
    
- **生成质量**：回答的准确性、流畅度和相关性
    
- 准确性：回答是否正确。
    
- 流畅性：语言是否自然。
    
- 相关性：回答是否与问题紧密相关。
    
- **用户体验**：响应速度、交互友好性
    

用户体验评估主要关注应用的交互友好性，包括：

- 响应速度：回答的生成时间。
    
- 交互性：系统界面和交互设计是否直观。
    
- 稳定性：系统是否可靠，无明显错误。

## 4.5.2 评估及优化检索模块

**评估****检索模块的方法**：

- **指标评估**：使用准确率、召回率、F1值等指标
    

评估检索模块时，常用以下指标：

- 准确率：衡量检索结果的相关性。
    
- 召回率：衡量检索结果的覆盖范围。
    
- F1值：综合考虑准确率和召回率。
    

**评估检索模块**

```Python
from camel.embeddings import SentenceTransformerEncoder
from camel.retrievers import VectorRetriever
from camel.storages.vectordb_storages import QdrantStorage
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
from nltk.tokenize import word_tokenize
import numpy as np

# 初始化嵌入模型
embedding_model = SentenceTransformerEncoder(model_name='intfloat/e5-large-v2')

# 初始化向量存储
vector_storage = QdrantStorage(
    vector_dim=embedding_model.get_output_dim(),
    collection="test_collection",
    path="test_storage",
    collection_name="CAMEL AI 文档"
)

# 初始化检索器
vr = VectorRetriever(embedding_model=embedding_model, storage=vector_storage)

# 处理文档并构建向量数据库
vr.process(
    content="example_document.md",
)
```

这里可以使用我们用LLM生成的一个示例md文档作为我们要检索的文档，使用本地的embedding模型和向量检索器。

暂时无法在飞书文档外展示此内容

在这里我们设置一些问题和我们预期的标准答案。

```Python
test_queries = [
    {
        "query": "什么是CAMEL AI？",
        "expected_answers": ["CAMEL AI 是一个开源的、社区驱动的AI框架。"]
    },
    {
        "query": "如何开始使用CAMEL AI？",
        "expected_answers": ["首先安装框架：`pip install camel-ai`，然后引入必要的模块。"]
    },
    {
        "query": "CAMEL AI 的主要特点是什么？",
        "expected_answers": ["模块化设计、易用性和扩展性。"]
    }
]
```

之后，我们定义我们的评估指标，我们计算检索出的结果和我们预期结果之间的余弦相似度，并且认为超过一定范围时检索的结果是符合预期的。

```Python
# 定义评估指标
def calculate_precision(retrieved, relevant, threshold=0.5):
    """计算精确率（Precision），当相似度超过阈值时认为是正确的"""
    correct = 0
    for r in retrieved:
        for rel in relevant:
            similarity = compute_similarity(rel, r)
            if similarity >= threshold:
                correct += 1
                break
    return correct / len(retrieved) if retrieved else 0

def calculate_recall(retrieved, relevant, threshold=0.5):
    """计算召回率（Recall），当相似度超过阈值时认为是正确的"""
    correct = 0
    for rel in relevant:
        for r in retrieved:
            similarity = compute_similarity(rel, r)
            if similarity >= threshold:
                correct += 1
                break
    return correct / len(relevant) if relevant else 0

def calculate_f1(precision, recall):
    """计算F1值"""
    return 2 * (precision * recall) / (precision + recall) if (precision + recall) else 0

def compute_similarity(expected, retrieved):
    """计算预期答案与检索结果的相似度"""
    vectorizer = TfidfVectorizer()
    tfidf = vectorizer.fit_transform([expected, retrieved])
    similarity_matrix = cosine_similarity(tfidf, tfidf)
    return similarity_matrix[0, 1]

def evaluate_retrieval(query, expected_answers, threshold=0.5, top_k=1):
    """评估单个查询的检索质量"""
    results = vr.query(query=query, top_k=top_k)
    retrieved_texts = [result["text"] for result in results]
    
    # 计算精确率、召回率和F1值
    precision = calculate_precision(retrieved_texts, expected_answers, threshold)
    recall = calculate_recall(retrieved_texts, expected_answers, threshold)
    f1 = calculate_f1(precision, recall)
    
    # 计算平均相似度
    similarities = []
    for expected, retrieved in zip(expected_answers, retrieved_texts):
        similarities.append(compute_similarity(expected, retrieved))
    avg_similarity = np.mean(similarities) if similarities else 0
    
    return {
        "precision": precision,
        "recall": recall,
        "f1": f1,
        "avg_similarity": avg_similarity,
        "retrieved_texts": retrieved_texts
    }
```

下面我们执行评估：

```Python
# 执行评估
evaluation_results = []
for test_case in test_queries:
    query = test_case["query"]
    expected_answers = test_case["expected_answers"]
    
    evaluation = evaluate_retrieval(query, expected_answers)
    
    evaluation_results.append({
        "query": query,
        "expected_answers": expected_answers,
        "evaluation": evaluation
    })
    
    # 打印详细结果
    print(f"Query: {query}")
    print(f"Expected Answers: {expected_answers}")
    print(f"Retrieved Results: {evaluation['retrieved_texts']}")
    print(f"Precision: {evaluation['precision']:.4f}")
    print(f"Recall: {evaluation['recall']:.4f}")
    print(f"F1 Score: {evaluation['f1']:.4f}")
    print(f"Average Similarity: {evaluation['avg_similarity']:.4f}")
    print("-" * 100)

# 计算整体评估结果
total_precision = sum(result["evaluation"]["precision"] for result in evaluation_results) / len(evaluation_results)
total_recall = sum(result["evaluation"]["recall"] for result in evaluation_results) / len(evaluation_results)
total_f1 = sum(result["evaluation"]["f1"] for result in evaluation_results) / len(evaluation_results)
total_similarity = sum(result["evaluation"]["avg_similarity"] for result in evaluation_results) / len(evaluation_results)

print("\n整体评估结果:")
print(f"Average Precision: {total_precision:.4f}")
print(f"Average Recall: {total_recall:.4f}")
print(f"Average F1 Score: {total_f1:.4f}")
print(f"Average Similarity: {total_similarity:.4f}")

>>>
Query: 什么是CAMEL AI？
Expected Answers: ['CAMEL AI 是一个开源的、社区驱动的AI框架。']
Retrieved Results: ['CAMEL AI 介绍\n\nCAMEL AI 是一个开源的、社区驱动的AI框架，旨在简化AI应用的开发和部署。该框架提供了多种功能模块，包括数据加载、特征工程、模型训练和部署等。\n\n主要特点\n\n模块化设计：用户可以根据需求选择性地加载不同的功能模块。\n\n易用性：提供了简单易用的API接口，降低了开发门槛。\n\n拓展性：支持多种模型和后端服务，方便用户根据需求进行扩展。\n\n常见问题\n\n如何开始使用CAMEL AI？\n\n首先安装框架：pip install camel-ai\n\n引入必要的模块：from camel import *\n\n参考官方文档：CAMEL AI官方文档']
Precision: 1.0000
Recall: 1.0000
F1 Score: 1.0000
Average Similarity: 0.5722
----------------------------------------------------------------------------------------------------
Query: 如何开始使用CAMEL AI？
Expected Answers: ['首先安装框架：`pip install camel-ai`，然后引入必要的模块。']
Retrieved Results: ['CAMEL AI 介绍\n\nCAMEL AI 是一个开源的、社区驱动的AI框架，旨在简化AI应用的开发和部署。该框架提供了多种功能模块，包括数据加载、特征工程、模型训练和部署等。\n\n主要特点\n\n模块化设计：用户可以根据需求选择性地加载不同的功能模块。\n\n易用性：提供了简单易用的API接口，降低了开发门槛。\n\n拓展性：支持多种模型和后端服务，方便用户根据需求进行扩展。\n\n常见问题\n\n如何开始使用CAMEL AI？\n\n首先安装框架：pip install camel-ai\n\n引入必要的模块：from camel import *\n\n参考官方文档：CAMEL AI官方文档']
Precision: 0.0000
Recall: 0.0000
F1 Score: 0.0000
Average Similarity: 0.4752
----------------------------------------------------------------------------------------------------
Query: CAMEL AI 的主要特点是什么？
Expected Answers: ['模块化设计、易用性和扩展性。']
Retrieved Results: ['CAMEL AI 介绍\n\nCAMEL AI 是一个开源的、社区驱动的AI框架，旨在简化AI应用的开发和部署。该框架提供了多种功能模块，包括数据加载、特征工程、模型训练和部署等。\n\n主要特点\n\n模块化设计：用户可以根据需求选择性地加载不同的功能模块。\n\n易用性：提供了简单易用的API接口，降低了开发门槛。\n\n拓展性：支持多种模型和后端服务，方便用户根据需求进行扩展。\n\n常见问题\n\n如何开始使用CAMEL AI？\n\n首先安装框架：pip install camel-ai\n\n引入必要的模块：from camel import *\n\n参考官方文档：CAMEL AI官方文档']
Precision: 0.0000
Recall: 0.0000
F1 Score: 0.0000
Average Similarity: 0.0502
----------------------------------------------------------------------------------------------------
...
Average Precision: 0.3333
Average Recall: 0.3333
Average F1 Score: 0.3333
Average Similarity: 0.3659
```

通过以上的步骤，我们可以完成一个简单检索模块的评估。下面我们来看一下如何优化我们的检索模块。

首先我们会发现在上面第三条检索的结果其实是涵盖了我们的预期结果的，但是由于我们使用的是基于TF-IDF的余弦相似度。导致了其得分较低

首先，我们简单介绍一下TF-IDF的基本原理和它在相似度计算中的应用。TF-IDF（词频-逆向文件频率）是一种用于信息检索和文本挖掘的常用加权技术，用于评估一个词在文档中的重要程度。其核心思想是：如果某个词在一篇文档中出现的频率高，并且在其他文档中很少出现，则认为该词具有很好的类别区分能力。

这种方法在我们第三条结果出现的问题是：

**忽略语义信息**：TF-IDF基于词频统计，无法捕捉词语之间的语义关系。例如，“汽车”和“车辆”在语义上是相近的，但TF-IDF会将其视为完全不同的词。

而且预期的结果和检索到的结果字数差距较大，导致两条结果的在基于TF-IDF的余弦相似度下相差较大。这里我们可以尝试使用Embedding模型来将结果转成向量之后再计算余弦相似度。它的特点如下：

**优点**：精准捕捉语义和语境。 **缺点**：计算资源消耗大。

```Python
#我们将原有的compute_similarity函数替换一下

# def compute_similarity(expected, retrieved):
#     """计算预期答案与检索结果的相似度"""
#     vectorizer = TfidfVectorizer()
#     tfidf = vectorizer.fit_transform([expected, retrieved])
#     similarity_matrix = cosine_similarity(tfidf, tfidf)
#     return similarity_matrix[0, 1]

def compute_similarity(expected, retrieved):
    """计算预期答案与检索结果的相似度"""
    embeddings = embedding_model.embed_list([expected, retrieved])
    return cosine_similarity([embeddings[0]], [embeddings[1]])[0][0]
```

然后再重新运行一下评估函数：

```Python
# 执行评估
evaluation_results = []
for test_case in test_queries:
    query = test_case["query"]
    expected_answers = test_case["expected_answers"]
    
    evaluation = evaluate_retrieval(query, expected_answers)
    
    evaluation_results.append({
        "query": query,
        "expected_answers": expected_answers,
        "evaluation": evaluation
    })
    
    # 打印详细结果
    print(f"Query: {query}")
    print(f"Expected Answers: {expected_answers}")
    print(f"Retrieved Results: {evaluation['retrieved_texts']}")
    print(f"Precision: {evaluation['precision']:.4f}")
    print(f"Recall: {evaluation['recall']:.4f}")
    print(f"F1 Score: {evaluation['f1']:.4f}")
    print(f"Average Similarity: {evaluation['avg_similarity']:.4f}")
    print("-" * 100)

# 计算整体评估结果
total_precision = sum(result["evaluation"]["precision"] for result in evaluation_results) / len(evaluation_results)
total_recall = sum(result["evaluation"]["recall"] for result in evaluation_results) / len(evaluation_results)
total_f1 = sum(result["evaluation"]["f1"] for result in evaluation_results) / len(evaluation_results)
total_similarity = sum(result["evaluation"]["avg_similarity"] for result in evaluation_results) / len(evaluation_results)

print("\n整体评估结果:")
print(f"Average Precision: {total_precision:.4f}")
print(f"Average Recall: {total_recall:.4f}")
print(f"Average F1 Score: {total_f1:.4f}")
print(f"Average Similarity: {total_similarity:.4f}")

>>>
Query: 什么是CAMEL AI？
Expected Answers: ['CAMEL AI 是一个开源的、社区驱动的AI框架。']
Retrieved Results: ['CAMEL AI 介绍\n\nCAMEL AI 是一个开源的、社区驱动的AI框架，旨在简化AI应用的开发和部署。该框架提供了多种功能模块，包括数据加载、特征工程、模型训练和部署等。\n\n主要特点\n\n模块化设计：用户可以根据需求选择性地加载不同的功能模块。\n\n易用性：提供了简单易用的API接口，降低了开发门槛。\n\n拓展性：支持多种模型和后端服务，方便用户根据需求进行扩展。\n\n常见问题\n\n如何开始使用CAMEL AI？\n\n首先安装框架：pip install camel-ai\n\n引入必要的模块：from camel import *\n\n参考官方文档：CAMEL AI官方文档']
Precision: 1.0000
Recall: 1.0000
F1 Score: 1.0000
Average Similarity: 0.9024
----------------------------------------------------------------------------------------------------
Query: 如何开始使用CAMEL AI？
Expected Answers: ['首先安装框架：`pip install camel-ai`，然后引入必要的模块。']
Retrieved Results: ['CAMEL AI 介绍\n\nCAMEL AI 是一个开源的、社区驱动的AI框架，旨在简化AI应用的开发和部署。该框架提供了多种功能模块，包括数据加载、特征工程、模型训练和部署等。\n\n主要特点\n\n模块化设计：用户可以根据需求选择性地加载不同的功能模块。\n\n易用性：提供了简单易用的API接口，降低了开发门槛。\n\n拓展性：支持多种模型和后端服务，方便用户根据需求进行扩展。\n\n常见问题\n\n如何开始使用CAMEL AI？\n\n首先安装框架：pip install camel-ai\n\n引入必要的模块：from camel import *\n\n参考官方文档：CAMEL AI官方文档']
Precision: 1.0000
Recall: 1.0000
F1 Score: 1.0000
Average Similarity: 0.9148
----------------------------------------------------------------------------------------------------
Query: CAMEL AI 的主要特点是什么？
Expected Answers: ['模块化设计、易用性和扩展性。']
Retrieved Results: ['CAMEL AI 介绍\n\nCAMEL AI 是一个开源的、社区驱动的AI框架，旨在简化AI应用的开发和部署。该框架提供了多种功能模块，包括数据加载、特征工程、模型训练和部署等。\n\n主要特点\n\n模块化设计：用户可以根据需求选择性地加载不同的功能模块。\n\n易用性：提供了简单易用的API接口，降低了开发门槛。\n\n拓展性：支持多种模型和后端服务，方便用户根据需求进行扩展。\n\n常见问题\n\n如何开始使用CAMEL AI？\n\n首先安装框架：pip install camel-ai\n\n引入必要的模块：from camel import *\n\n参考官方文档：CAMEL AI官方文档']
Precision: 1.0000
Recall: 1.0000
F1 Score: 1.0000
Average Similarity: 0.8000
----------------------------------------------------------------------------------------------------
...
Average Precision: 1.0000
Average Recall: 1.0000
Average F1 Score: 1.0000
Average Similarity: 0.8724
```

可以发现，这次评估的结果更加符合我们人类的标准。

另外我们可以发现，我们每次检索到的内容其实完全一样，这是因为VectorRetriever会默认将文档按照500字为间隔来划分，我们将这里我们可以调整一下chunk的大小，之后重新划分文档：

```Python
# 初始化向量存储
vector_storage = QdrantStorage(
    vector_dim=embedding_model.get_output_dim(),
    collection="test_collection",
    path="test_storage",
    collection_name="CAMEL AI 文档"
)

# 初始化检索器
vr = VectorRetriever(embedding_model=embedding_model, storage=vector_storage)

vr.process(
    content="example_document.md",
    max_characters=100,
    should_chunk=True,
)
```

然后再次检索：

```Python
# 执行评估
evaluation_results = []
for test_case in test_queries:
    query = test_case["query"]
    expected_answers = test_case["expected_answers"]
    
    evaluation = evaluate_retrieval(query, expected_answers)
    
    evaluation_results.append({
        "query": query,
        "expected_answers": expected_answers,
        "evaluation": evaluation
    })
    
    # 打印详细结果
    print(f"Query: {query}")
    print(f"Expected Answers: {expected_answers}")
    print(f"Retrieved Results: {evaluation['retrieved_texts']}")
    print(f"Precision: {evaluation['precision']:.4f}")
    print(f"Recall: {evaluation['recall']:.4f}")
    print(f"F1 Score: {evaluation['f1']:.4f}")
    print(f"Average Similarity: {evaluation['avg_similarity']:.4f}")
    print("-" * 100)

# 计算整体评估结果
total_precision = sum(result["evaluation"]["precision"] for result in evaluation_results) / len(evaluation_results)
total_recall = sum(result["evaluation"]["recall"] for result in evaluation_results) / len(evaluation_results)
total_f1 = sum(result["evaluation"]["f1"] for result in evaluation_results) / len(evaluation_results)
total_similarity = sum(result["evaluation"]["avg_similarity"] for result in evaluation_results) / len(evaluation_results)

print("\n整体评估结果:")
print(f"Average Precision: {total_precision:.4f}")
print(f"Average Recall: {total_recall:.4f}")
print(f"Average F1 Score: {total_f1:.4f}")
print(f"Average Similarity: {total_similarity:.4f}")

>>>
Query: 什么是CAMEL AI？
Expected Answers: ['CAMEL AI 是一个开源的、社区驱动的AI框架。']
Retrieved Results: ['CAMEL AI 介绍\n\nCAMEL AI 是一个开源的、社区驱动的AI框架，旨在简化AI应用的开发和部署。该框架提供了多种功能模块，包括数据加载、特征工程、模型训练和部署等。']
Precision: 1.0000
Recall: 1.0000
F1 Score: 1.0000
Average Similarity: 0.9584
----------------------------------------------------------------------------------------------------
Query: 如何开始使用CAMEL AI？
Expected Answers: ['首先安装框架：`pip install camel-ai`，然后引入必要的模块。']
Retrieved Results: ['常见问题\n\n如何开始使用CAMEL AI？\n\n首先安装框架：pip install camel-ai\n\n引入必要的模块：from camel import *\n\n参考官方文档：CAMEL AI官方文档']
Precision: 1.0000
Recall: 1.0000
F1 Score: 1.0000
Average Similarity: 0.9604
----------------------------------------------------------------------------------------------------
Query: CAMEL AI 的主要特点是什么？
Expected Answers: ['模块化设计、易用性和扩展性。']
Retrieved Results: ['CAMEL AI 介绍\n\nCAMEL AI 是一个开源的、社区驱动的AI框架，旨在简化AI应用的开发和部署。该框架提供了多种功能模块，包括数据加载、特征工程、模型训练和部署等。']
Precision: 1.0000
Recall: 1.0000
F1 Score: 1.0000
Average Similarity: 0.8103
----------------------------------------------------------------------------------------------------
...
Average Precision: 1.0000
Average Recall: 1.0000
Average F1 Score: 1.0000
Average Similarity: 0.9097
```

可以发现效果又更近了一步。

更多的调整方向可以参考以下几点：

- **参数调整**：优化嵌入模型和检索算法的参数
    

优化嵌入模型和检索算法的参数，例如：

- 调整嵌入向量的维度。
    
- 优化检索的相似度计算方法（如欧几里得距离、余弦相似度）。
    
- 在自身场景下微调嵌入模型通过效果是明显的
    
- **数据增强**：扩充知识库，提高覆盖面
    

通过扩充知识库提高覆盖面，例如：

- 添加更多高质量的知识数据。
    
- 利用数据增强技术生成多样化的知识表达。
    
- **检索策略优化**：
    
- 分阶段检索
    
- 混合检索(如TF-IDF + 语义模型)
    
- 实时反优化



## 4.5.3 评估及优化生成模块

优化生成模块的方法：

- **质量评估**：使用BLEU、ROUGE等自动指标和人工评估
    

生成模块的评估可以分为自动评估和人工评估：

- 自动评估：使用BLEU、ROUGE等指标衡量生成文本的质量。
    
- 人工评估：通过专家或用户打分，评估文本的准确性、流畅性和相关性。
    
- **上下文增强**：提供更丰富的上下文信息
    
- 为生成模型提供更丰富的上下文信息，例如问题背景或用户历史记录。
    

代码示例：以下展示了如何评估生成模块的回答质量。

```Python
from rouge_score import rouge_scorer
from nltk.translate.bleu_score import sentence_bleu
from nltk.tokenize import word_tokenize

# 示例数据
reference = "RAG combines retrieval and generation for QA."
generated = "RAG integrates retrieval and generation for question answering."

# 使用ROUGE评估
scorer = rouge_scorer.RougeScorer(['rouge1', 'rougeL'], use_stemmer=True)
scores = scorer.score(reference, generated)

# 使用BLEU评估
reference_tokens = word_tokenize(reference)
generated_tokens = word_tokenize(generated)
bleu_score = sentence_bleu([reference_tokens], generated_tokens)

print(f"ROUGE-1: {scores['rouge1'].fmeasure:.2f}")
print(f"ROUGE-L: {scores['rougeL'].fmeasure:.2f}")
print(f"BLEU Score: {bleu_score:.2f}")
```


# 4.6 Graph RAG 应用实战

## 4.6.1 Graph RAG以及与传统 RAG 的优劣

Graph RAG 是将知识图谱（Knowledge Graph）引入检索增强生成（RAG）框架的一种扩展形式。它利用结构化的知识显式表示实体及其关系，从而显著提升系统的推理能力和回答准确性。相比于传统 RAG 仅基于向量检索的机制，Graph RAG 在复杂任务中具有独特的优势。

**优点：深度理解**：通过显式的实体和关系表达，Graph RAG 能够支持复杂的问答和逻辑推理。**高准确性**：由于知识图谱中知识的结构化表示，减少了生成模型出现幻觉现象（hallucination）的可能性。

**缺点：构建复杂**：知识图谱的构建和维护需要大量时间和资源投入。**灵活性有限**：对于实时更新和动态信息支持较差，难以应对快速变化的场景。

## 4.6.2 图数据库介绍

图数据库是 Graph RAG 的核心组件，用于存储和管理知识图谱。它能够高效处理复杂的关系查询，同时提供灵活的结构和强大的查询能力。

**特点：高效的关系查询**：图数据库优化了实体与实体之间关系的查找和操作，性能优于传统关系型数据库。**灵活的结构**：支持动态添加节点（实体）和边（关系），能够应对多样化的数据变化。**强大的查询语言**：如 Neo4j 的 Cypher，方便用户编写复杂查询逻辑。

**常用图数据库：**

- **Neo4j**：功能强大，易于使用的企业级图数据库。
    
- **JanusGraph**：分布式的开源图数据库，适合大规模图数据管理。

## 4.6.3 构建三元组并上传图数据库

知识图谱的核心是三元组（Triplets），由节点、关系、属性组成：
**节点（Node/Entity）**：表示实体，是图中的顶点
**关系（Relationship/Edge）**：表示实体之间的联系，是图中的边
**属性（Property/Attribute）**：节点或关系的特征描述

1. **信息抽取**
    

之前我们可能通过一些NLP技术来做信息的抽取，现在我们可以直接使用LLM来完成这件事情。例如我们通过一些简单的prompt工程来完成这个目的：

```Python
from camel.models import ModelFactory
from camel.types import ModelPlatformType
from camel.loaders import UnstructuredIO
from camel.agents import ChatAgent

model = ModelFactory.create(
    model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
    model_type="Qwen/Qwen2.5-72B-Instruct",
    url='https://api-inference.modelscope.cn/v1/',
    api_key='你的api密钥'
)

sys_msg =  """
            你是一个图数据库专家，你的任务是从给定的内容中提取实体和关系，构建知识图谱。
            
            知识图谱的基本组成：
            1. 节点（Node）：表示实体，包含id和type属性
            2. 关系（Relationship）：表示实体之间的联系
            3. 属性（Property）：节点或关系的附加信息

            示例输入：
            "小明，2008年9月13日出生，男。五行属水，性格开朗。"

            期望输出：
            Nodes:
            Node(id="小明", type="人")
            Node(id="水", type="五行")
            Node(id="开朗", type="性格")
            Node(id="2008年9月13日", type="时间")

            Relationships:
            Relationship(subj=Node(id="小明", type="人"), obj=Node(id="水", type="五行"), type="五行属性")
            Relationship(subj=Node(id="小明", type="人"), obj=Node(id="开朗", type="性格"), type="性格特征")
            Relationship(subj=Node(id="小明", type="人"), obj=Node(id="2008年9月13日", type="时间"), type="出生日期")

            请从以下内容中提取实体和关系：
            """
graphprocessor = ChatAgent(
    system_message=sys_msg,
    model=model,
    )

text_example = """
CAMEL和DATAWHALE是两个活跃的AI开源社区。
CAMEL致力于推动人工智能技术的发展，帮助开发者更好地进行AI研究和应用。
DateWhale通过开源项目和社区活动，促进知识分享和技术交流。这两个社区都为AI领域的创新和进步做出了重要贡献。
"""
```

我们首先通过一个prompt来定义来agent的功能，以及设置好我们案例文本。

```Python
response = graphprocessor.step(input_message= text_example)
print (response.msgs[0].content)

>>>
Nodes:
- Node(id="CAMEL", type="AI开源社区")
- Node(id="DATAWHALE", type="AI开源社区")
- Node(id="推动人工智能技术的发展", type="目标")
- Node(id="帮助开发者更好地进行AI研究和应用", type="目标")
- Node(id="通过开源项目和社区活动", type="方法")
- Node(id="促进知识分享和技术交流", type="目标")
- Node(id="AI领域的创新和进步", type="贡献")

Relationships:
- Relationship(subj=Node(id="CAMEL", type="AI开源社区"), obj=Node(id="推动人工智能技术的发展", type="目标"), type="致力于")
- Relationship(subj=Node(id="CAMEL", type="AI开源社区"), obj=Node(id="帮助开发者更好地进行AI研究和应用", type="目标"), type="帮助")
- Relationship(subj=Node(id="DATAWHALE", type="AI开源社区"), obj=Node(id="通过开源项目和社区活动", type="方法"), type="通过")
- Relationship(subj=Node(id="DATAWHALE", type="AI开源社区"), obj=Node(id="促进知识分享和技术交流", type="目标"), type="促进")
- Relationship(subj=Node(id="CAMEL", type="AI开源社区"), obj=Node(id="AI领域的创新和进步", type="贡献"), type="做出贡献")
- Relationship(subj=Node(id="DATAWHALE", type="AI开源社区"), obj=Node(id="AI领域的创新和进步", type="贡献"), type="做出贡献")
```

可以看到，对于信息抽取这个任务，LLM能完成的相当出色。当然如果不想自己写prompt的话，CAMEL也有预设好的KnowledgeGraphAgent供我们一键调用，更改这里的参数_`parse_graph_elements`_可以设定Agent返回的信息格式，False返回的是一个字符串，设置为True则返回一个自定义的GraphElement类：

```Python
uio = UnstructuredIO()
kg_agent = KnowledgeGraphAgent(model=model)

# 从给定文本创建一个元素
element_example = uio.create_element_from_text(
    text=text_example, element_id="0"
)

# 让知识图谱Agent提取节点和关系信息
ans_element = kg_agent.run(element_example, parse_graph_elements=False)
print(ans_element)

>>>
### Nodes

- Node(id='CAMEL', type='Community')
- Node(id='DATAWHALE', type='Community')
- Node(id='AI', type='Field')
- Node(id='Developers', type='Group')
- Node(id='Research and Application', type='Activity')
- Node(id='Knowledge Sharing', type='Activity')
- Node(id='Technical Exchange', type='Activity')

### Relationships

- Relationship(subj=Node(id='CAMEL', type='Community'), obj=Node(id='AI', type='Field'), type='ContributesTo')
- Relationship(subj=Node(id='CAMEL', type='Community'), obj=Node(id='Developers', type='Group'), type='Helps')
- Relationship(subj=Node(id='CAMEL', type='Community'), obj=Node(id='Research and Application', type='Activity'), type='Promotes')
- Relationship(subj=Node(id='DATAWHALE', type='Community'), obj=Node(id='AI', type='Field'), type='ContributesTo')
- Relationship(subj=Node(id='DATAWHALE', type='Community'), obj=Node(id='Knowledge Sharing', type='Activity'), type='Facilitates')
- Relationship(subj=Node(id='DATAWHALE', type='Community'), obj=Node(id='Technical Exchange', type='Activity'), type='Facilitates')
```

2. **上传数据库**
    

现在我们有了节点和关系信息，下一步就该把他们上传到数据库里了。

首先我们要初始化我们的图数据库，这里我们可以使用[Neo4j(点击跳转)](https://neo4j.com/):

```Python
n4j = Neo4jGraph(
    url="你的url",
    username="neo4j",
    password="你的password",
)
```

CAMEL已经将上传到图数据这一个操作为我们一键集成，我们只需要使用一个简单的命令调用即可(需要搭配KnowledgeGraphAgent一起使用，设定parse_graph_elements=True)：

```Python
# 检查实体信息
graph_elements = kg_agent.run(element_example, parse_graph_elements=True)
print(graph_elements)

>>>
nodes=[Node(id='CAMEL', type='Community', properties={'source': 'agent_created'}), Node(id='DATAWHALE', type='Community', properties={'source': 'agent_created'}), Node(id='Artificial Intelligence', type='Field', properties={'source': 'agent_created'}), Node(id='Developers', type='Group', properties={'source': 'agent_created'}), Node(id='Knowledge Sharing', type='Activity', properties={'source': 'agent_created'}), Node(id='Technical Exchange', type='Activity', properties={'source': 'agent_created'})] relationships=[Relationship(subj=Node(id='CAMEL', type='Community', properties={'source': 'agent_created'}), obj=Node(id='Artificial Intelligence', type='Field', properties={'source': 'agent_created'}), type='PromotesDevelopment', properties={'source': 'agent_created'}), Relationship(subj=Node(id='CAMEL', type='Community', properties={'source': 'agent_created'}), obj=Node(id='Developers', type='Group', properties={'source': 'agent_created'}), type='Helps', properties={'source': 'agent_created'}), Relationship(subj=Node(id='DATAWHALE', type='Community', properties={'source': 'agent_created'}), obj=Node(id='Artificial Intelligence', type='Field', properties={'source': 'agent_created'}), type='Promotes', properties={'source': 'agent_created'}), Relationship(subj=Node(id='DATAWHALE', type='Community', properties={'source': 'agent_created'}), obj=Node(id='Knowledge Sharing', type='Activity', properties={'source': 'agent_created'}), type='Facilitates', properties={'source': 'agent_created'}), Relationship(subj=Node(id='DATAWHALE', type='Community', properties={'source': 'agent_created'}), obj=Node(id='Technical Exchange', type='Activity', properties={'source': 'agent_created'}), type='Facilitates', properties={'source': 'agent_created'}), Relationship(subj=Node(id='CAMEL', type='Community', properties={'source': 'agent_created'}), obj=Node(id='Artificial Intelligence', type='Field', properties={'source': 'agent_created'}), type='ContributesTo', properties={'source': 'agent_created'}), Relationship(subj=Node(id='DATAWHALE', type='Community', properties={'source': 'agent_created'}), obj=Node(id='Artificial Intelligence', type='Field', properties={'source': 'agent_created'}), type='ContributesTo', properties={'source': 'agent_created'})] source=<unstructured.documents.elements.Text object at 0x000001BB8B599460>
```

将提取的图信息添加到 Neo4j 数据库中：

```Python
n4j.add_graph_elements(graph_elements=[graph_elements])
```

![](https://fmhw1n4zpn.feishu.cn/space/api/box/stream/download/asynccode/?code=ZGE1MDJiOTg1NGM1YmY1YjZmMGQ5MTRkMmU0ZTcwNTZfVzNUTjBvMTRzd3l1aE9haDZad0FvUE5MUTdDSzM4QnFfVG9rZW46UVZFWmI3ZzBrb1dDOHp4WnJPV2N4djFxbjNlXzE3NDAzMjYwMzk6MTc0MDMyOTYzOV9WNA)

我们再回到neo4j就可以看到我们构建的知识图谱啦！


## 4.6.4 实践案例

如何以混合方式运行 RAG，结合向量检索和知识图谱检索，以查询和探索存储的知识。

首先我们使用本地部署的e5-large-v2作为我们的embedding模型(如果本地没有的话会自动下载)。

```Python
from camel.models import ModelFactory
from camel.types import ModelPlatformType, ModelType
from camel.loaders import UnstructuredIO
from camel.storages import Neo4jGraph
from camel.retrievers import AutoRetriever
from camel.types import StorageType
from camel.agents import ChatAgent, KnowledgeGraphAgent
from camel.messages import BaseMessage
from camel.embeddings import SentenceTransformerEncoder

# 设置检索器
camel_retriever = AutoRetriever(
    vector_storage_local_path="local_data/embedding_storage",
    storage_type=StorageType.QDRANT,
    embedding_model=SentenceTransformerEncoder(model_name='intfloat/e5-large-v2'),
)

model = ModelFactory.create(
    model_platform=ModelPlatformType.OPENAI_COMPATIBLE_MODEL,
    model_type="Qwen/Qwen2.5-72B-Instruct",
)

n4j = Neo4jGraph(
    url="你的url",
    username="你的username",
    password="你的密码",
)

uio = UnstructuredIO()
kg_agent = KnowledgeGraphAgent(model=model)
```

之后我们设置好我们想了解的内容，这里我们首先让它根据向量检索的方式来检索相关信息：

```Python
# 设置query
query="DataWhale和CAMEL之间是什么关系。"

# 使用向量检索器获取相关内容
vector_result = camel_retriever.run_vector_retriever(
    query=query,
    contents="""在一个神奇的动物王国里，住着一只聪明的骆驼，名叫CAMEL，以及一只智慧的鲸鱼，名叫DataWhale。CAMEL生活在辽阔的沙漠中，而DataWhale则畅游在无边无际的海洋里。虽然它们的栖息地截然不同，但它们都对探索新知充满了浓厚的兴趣。

有一天，CAMEL在沙漠中偶然发现了一块古老的石板，上面刻满了奇怪的符号和图案。CAMEL意识到这可能是一份通往巨大宝藏的地图，但它无法解读这些符号。于是，它决定去寻找帮助。

与此同时，DataWhale在海洋深处发现了一卷古老的羊皮纸，上面也布满了类似的符号。这让DataWhale感到非常好奇，因为它知道这些符号可能蕴藏着某种秘密，但它同样无法破译。

通过一只飞翔在天空中的信使鸟，CAMEL和DataWhale得知彼此的发现，并决定合作解开这个谜团。骆驼踏上了漫长的旅程，穿越沙漠来到了海洋边缘，而鲸鱼则游到岸边，与CAMEL会合。

在一起研究这些古老的符号时，CAMEL运用了它在沙漠中磨炼出的耐心和智慧，而DataWhale则利用它在海洋中获得的知识和洞察力。经过一番努力，它们终于解读出这些符号的含义。原来，这些符号描绘的是一个连接沙漠和海洋的秘密通道，通道的尽头藏着一座知识的宝库。

满怀着激动与期待，CAMEL和DataWhale沿着地图所指引的方向，一同踏上了寻找宝库的旅程。一路上，它们克服了重重困难，彼此扶持与信任，终于找到了那座传说中的宝库。里面并不是金银财宝，而是无数的古老书籍和知识卷轴。

通过这次冒险，CAMEL和DataWhale不仅获得了丰富的知识，还建立了深厚的友谊。它们将这些知识带回了各自的家园，与其他动物分享，从而推动了整个动物王国的进步与发展。

这个故事告诉我们，不同背景和能力的个体，通过合作与分享，能够创造出超越想象的成果，开拓出更为广阔的未来。CAMEL和DataWhale的友谊也成为了动物王国中流传不息的传奇。""",
)

# 打印向量检索的结果
print(vector_result)

>>>
{'Original Query': 'DataWhale和CAMEL之间是什么关系。', 'Retrieved Context': ['在一个神奇的动物王国里，住着一只聪明的骆驼，名叫CAMEL，以及一只智慧的鲸鱼，名叫DataWhale。CAMEL生活在辽阔的沙漠中，而DataWhale则畅游在无边无际的海洋里。虽然它们的栖息地截然不同，但它们都对探索新知充满了浓厚的兴趣。\n\n有一天，CAMEL在沙漠中偶然发现了一块古老的石板，上面刻满了奇怪的符号和图案。CAMEL意识到这可能是一份通往巨大宝藏的地图，但它无法解读这些符号。于是，它决定去寻找帮助。\n\n与此同时，DataWhale在海洋深处发现了一卷古老的羊皮纸，上面也布满了类似的符号。这让DataWhale感到非常好奇，因为它知道这些符号可能蕴藏着某种秘密，但它同样无法破译。\n\n通过一只飞翔在天空中的信使鸟，CAMEL和DataWhale得知彼此的发现，并决定合作解开这个谜团。骆驼踏上了漫长的旅程，穿越沙漠来到了海洋边缘，而鲸鱼则游到岸边，与CAMEL会合。']}
```

接下来，我们可以创建我们的知识图谱：

```Python
# 从CRAB网站解析内容，并使用知识图谱Agent创建知识图谱数据，将信息存储到图数据库中。

elements = uio.create_element_from_text(
    text="""在一个神奇的动物王国里，住着一只聪明的骆驼，名叫CAMEL，以及一只智慧的鲸鱼，名叫DataWhale。CAMEL生活在辽阔的沙漠中，而DataWhale则畅游在无边无际的海洋里。虽然它们的栖息地截然不同，但它们都对探索新知充满了浓厚的兴趣。

有一天，CAMEL在沙漠中偶然发现了一块古老的石板，上面刻满了奇怪的符号和图案。CAMEL意识到这可能是一份通往巨大宝藏的地图，但它无法解读这些符号。于是，它决定去寻找帮助。

与此同时，DataWhale在海洋深处发现了一卷古老的羊皮纸，上面也布满了类似的符号。这让DataWhale感到非常好奇，因为它知道这些符号可能蕴藏着某种秘密，但它同样无法破译。

通过一只飞翔在天空中的信使鸟，CAMEL和DataWhale得知彼此的发现，并决定合作解开这个谜团。骆驼踏上了漫长的旅程，穿越沙漠来到了海洋边缘，而鲸鱼则游到岸边，与CAMEL会合。

在一起研究这些古老的符号时，CAMEL运用了它在沙漠中磨炼出的耐心和智慧，而DataWhale则利用它在海洋中获得的知识和洞察力。经过一番努力，它们终于解读出这些符号的含义。原来，这些符号描绘的是一个连接沙漠和海洋的秘密通道，通道的尽头藏着一座知识的宝库。

满怀着激动与期待，CAMEL和DataWhale沿着地图所指引的方向，一同踏上了寻找宝库的旅程。一路上，它们克服了重重困难，彼此扶持与信任，终于找到了那座传说中的宝库。里面并不是金银财宝，而是无数的古老书籍和知识卷轴。

通过这次冒险，CAMEL和DataWhale不仅获得了丰富的知识，还建立了深厚的友谊。它们将这些知识带回了各自的家园，与其他动物分享，从而推动了整个动物王国的进步与发展。

这个故事告诉我们，不同背景和能力的个体，通过合作与分享，能够创造出超越想象的成果，开拓出更为广阔的未来。CAMEL和DataWhale的友谊也成为了动物王国中流传不息的传奇。"""
)
)

graph_element = kg_agent.run(elements, parse_graph_elements=True)
n4j.add_graph_elements(graph_elements=[graph_element])
```

下面这个漂亮的图谱就是我们创建的结果啦！

![](https://fmhw1n4zpn.feishu.cn/space/api/box/stream/download/asynccode/?code=ZWIwYzY5Mjc0OWMzYTdhNjA4OTUwNWZkNGU4MDk1YzVfaVJEWTVEUlYwWkFaQTNUcEpmZmVqdzU0dDRyYWJMWFZfVG9rZW46SklPTmIzZDQxb1c4eDd4VGxEdmNCT1hvbjJjXzE3NDAzMjYwNjY6MTc0MDMyOTY2Nl9WNA)

```Python
# 根据query创建一个元素
query_element = uio.create_element_from_text(
    text=query, element_id="1"
)

# 让知识图谱agent从查询中提取节点和关系信息
ans_element = kg_agent.run(query_element, parse_graph_elements=True)

>>>
nodes=[Node(id='DataWhale', type='Organization', properties={'source': 'agent_created'}), Node(id='CAMEL', type='Organization', properties={'source': 'agent_created'})] relationships=[Relationship(subj=Node(id='DataWhale', type='Organization', properties={'source': 'agent_created'}), obj=Node(id='CAMEL', type='Organization', properties={'source': 'agent_created'}), type='合作关系', properties={'source': 'agent_created'})] source=<unstructured.documents.elements.Text object at 0x00000202AF30AC30>
```

有细心的小伙伴应该发现了，我们在text中并没有给DataWhale或者CAMEL有'Organization'的描述，但是最后的结果却含有，这是因为在使用KnowledgeGraphAgent的run函数时会将检索的到的结果再经过一遍大模型的润色，我们如果想查询原始的数据可以使用neo4j的查询语句：

**匹配知识图谱存储中的实体：**

```Python
# 匹配从query中获得的实体在知识图谱存储内容中的信息
kg_result = []
for node in ans_element.nodes:
    n4j_query = f"""
MATCH (n {{id: '{node.id}'}})-[r]->(m)
RETURN 'Node ' + n.id + ' (label: ' + labels(n)[0] + ') has relationship ' + type(r) + ' with Node ' + m.id + ' (label: ' + labels(m)[0] + ')' AS Description
UNION
MATCH (n)<-[r]-(m {{id: '{node.id}'}})
RETURN 'Node ' + m.id + ' (label: ' + labels(m)[0] + ') has relationship ' + type(r) + ' with Node ' + n.id + ' (label: ' + labels(n)[0] + ')' AS Description
"""
    result = n4j.query(query=n4j_query)
    kg_result.extend(result)

kg_result = [item['Description'] for item in kg_result]

# 显示来自知识图谱数据库的结果
print(kg_result)

>>>
['Node DataWhale (label: Animal) has relationship LIVINGIN with Node 海洋 (label: Location)', 'Node DataWhale (label: Animal) has relationship DISCOVER with Node 古老羊皮纸 (label: Artifact)', 'Node DataWhale (label: Animal) has relationship TRAVELTO with Node 沙漠 (label: Location)', 'Node DataWhale (label: Animal) has relationship FIND with Node 知识的宝库 (label: Treasure)', 'Node CAMEL (label: Animal) has relationship LIVINGIN with Node 沙漠 (label: Location)', 'Node CAMEL (label: Animal) has relationship DISCOVER with Node 古代石板 (label: Artifact)', 'Node CAMEL (label: Animal) has relationship COOPERATE with Node DataWhale (label: Animal)', 'Node CAMEL (label: Animal) has relationship TRAVELTO with Node 海洋 (label: Location)', 'Node CAMEL (label: Animal) has relationship FIND with Node 知识的宝库 (label: Treasure)', 'Node CAMEL (label: Animal) has relationship SHAREKNOWLEDGE with Node DataWhale (label: Animal)']
```

这样就可以检索出我们query对应的这些信息啦。

```Python
# 合并来自向量搜索和知识图谱实体搜索的结果
comined_results = str(vector_result) + "\n".join(kg_result)

print(comined_results)
>>>
{'Original Query': 'DataWhale和CAMEL之间是什么关系', 'Retrieved Context': ['在一个神奇的动物王国里，住着一只聪明的骆驼，名叫CAMEL，以及一只智慧的鲸鱼，名叫DataWhale。CAMEL生活在辽阔的沙漠中，而DataWhale则畅游在无边无际的海洋里。虽然它们的栖息地截然不同，但它们都对探索新知充满了浓厚的兴趣。\n\n有一天，CAMEL在沙漠中偶然发现了一块古老的石板，上面刻满了奇怪的符号和图案。CAMEL意识到这可能是一份通往巨大宝藏的地图，但它无法解读这些符号。于是，它决定去寻找帮助。\n\n与此同时，DataWhale在海洋深处发现了一卷古老的羊皮纸，上面也布满了类似的符号。这让DataWhale感到非常好奇，因为它知道这些符号可能蕴藏着某种秘密，但它同样无法破译。\n\n通过一只飞翔在天空中的信使鸟，CAMEL和DataWhale得知彼此的发现，并决定合作解开这个谜团。骆驼踏上了漫长的旅程，穿越沙漠来到了海洋边缘，而鲸鱼则游到岸边，与CAMEL会合。']}Node DataWhale (label: Animal) has relationship LIVINGIN with Node 海洋 (label: Location)
Node DataWhale (label: Animal) has relationship DISCOVER with Node 古老羊皮纸 (label: Artifact)
Node DataWhale (label: Animal) has relationship TRAVELTO with Node 沙漠 (label: Location)
Node DataWhale (label: Animal) has relationship FIND with Node 知识的宝库 (label: Treasure)
Node CAMEL (label: Animal) has relationship LIVINGIN with Node 沙漠 (label: Location)
Node CAMEL (label: Animal) has relationship DISCOVER with Node 古代石板 (label: Artifact)
Node CAMEL (label: Animal) has relationship COOPERATE with Node DataWhale (label: Animal)
Node CAMEL (label: Animal) has relationship TRAVELTO with Node 海洋 (label: Location)
Node CAMEL (label: Animal) has relationship FIND with Node 知识的宝库 (label: Treasure)
Node CAMEL (label: Animal) has relationship SHAREKNOWLEDGE with Node DataWhale (label: Animal)
```

```Python
# 设置代理
sys_msg = BaseMessage.make_assistant_message(
    role_name="CAMEL Agent",
    content="""您是一个有用的助手来回答问题，
        我将给您原始查询和检索到的上下文，
    根据检索到的上下文回答原始查询。""",
)

camel_agent = ChatAgent(system_message=sys_msg,
                        model=model)

# 将检索到的信息传递给智能体
user_prompt=f"""
原始查询是 {query}
检索到的上下文是 {comined_results}
"""

user_msg = BaseMessage.make_user_message(
    role_name="CAMEL User", content=user_prompt
)

# 获取响应
agent_response = camel_agent.step(user_msg)

print(agent_response.msg.content)

>>>
DataWhale 和 CAMEL 之间的关系是合作和知识共享。尽管它们生活在不同的环境中——CAMEL 生活在沙漠，而 DataWhale 生活在海洋，但它们都发现了神秘的古代文物，分别是古代石板和古老羊皮纸。通过一只信使鸟的帮助，它们了解到对方的发现并决定合作解开这些文物的秘密。CAMEL 跨越沙漠来到海洋边缘，而 DataWhale 也游到岸边与 CAMEL 会合。最终，它们共同努力找到了知识的宝库。
```



## 4.6.5 进阶案例

如何利用设置和利用 CAMEL 的检索增强生成 （RAG） 与 Firecrawl 相结合，以实现高效的 Web 抓取、多代理角色扮演任务和知识图谱构建。我们将使用LLM 对 2024 年巴黎奥运会上的土耳其射击运动员进行全面研究。

在本笔记本中，您将探索：

- **CAMEL：**一个强大的多代理框架，支持 Retrieval-Augmented Generation 和多代理角色扮演场景，允许执行复杂的 AI 驱动任务。
    
- **Firecrawl**：一个强大的网络抓取工具，可简化从各种网页中提取和清理内容的过程。
    
- **AgentOps**：跟踪和分析 CAMEL Agent 的运行情况。
    
- **Qdrant**：一种高效的向量存储系统，与 Camel 的 AutoRetriever 一起使用，根据向量相似性存储和检索相关信息。
    
- **Neo4j**：领先的图数据库管理系统，用于构建和存储知识图谱，使实体之间的复杂关系能够高效映射和查询。
    
- **DuckDuckGo 搜索**： 在 SearchToolkit 中用于从 Web 收集相关 URL 和信息，作为检索初始内容的主要搜索引擎。
    
- **非结构化 IO：**用于内容分块，便于管理非结构化数据以实现更高效的处理。
    

首先我要给所需要的工具设置好API 密钥

您可以到[这里](https://app.agentops.ai/signin)从 AgentOps 获取**免费的** API 密钥

```Python
import os
from getpass import getpass

# 输入 AgentOps API 密钥
agentops_api_key = getpass('请输入您的 API 密钥: ')
os.environ["AGENTOPS_API_KEY"] = agentops_api_key
```

您可以到[这里](https://www.firecrawl.dev/)从 Firecrawl 获取**免费** API 密钥

```Python
firecrawl_api_key = getpass('Enter your API key: ')
os.environ["FIRECRAWL_API_KEY"] = firecrawl_api_key
```

Firecrawl 是一个强大的工具，可简化网页抓取和清理网页内容的过程。在本节中，我们将从 CAMEL AI 网站上的特定帖子中抓取内容作为示例。

```Python
from camel.loaders import Firecrawl

firecrawl = Firecrawl()

# 从指定的 URL 抓取并清理内容
response = firecrawl.scrape(
    url="https://www.camel-ai.org/post/crab"
)

print(response["markdown"])

>>>
Aug 9, 2024

# CRAB: Cross-environment Agent Benchmark for Multimodal Language Model Agents

Introducing CRAB: A Benchmark for Cross-Platform Multimodal Agents。

> Abstract: Recently, spearheaded by the CAMEL-AI community, a pioneer in open-source multi-agent projects, researchers from institutions such as King Abdullah University of Science and Technology, Oxford University, University of Tokyo, Carnegie Mellon University, Stanford University, and Tsinghua University have developed a cross-platform multimodal agent benchmark framework: CRAB, innovatively enabling agents to operate multiple devices simultaneously.

### Introduction

With the rapid development of multimodal large language models (MLLM), many agents capable of operating graphical user interfaces (GUIs) have emerged this year. Various companies have launched their innovative solutions, creating intense competition. GUI agents, leveraging powerful visual understanding and reasoning abilities of large models, can now efficiently and flexibly complete tasks such as booking appointments, shopping, and controlling smart homes.

**This raises the question: will future agents truly be able to sit in front of a computer and work on my behalf?**

However, in today's era of the Internet of Everything, most work requires the coordination of multiple devices. For example, taking a photo with a phone and then transferring it to a computer for editing involves crossing two different devices (environments). Currently, these GUI agents can only operate on a single device, making what is an easy task for humans exceedingly difficult for today's agents.

Researchers from the CAMEL-AI community noticed this problem and proposed the first cross-environment, multi-device agent benchmark framework—CRAB, the **CR** oss-environment **A** gent **B** enchmark.

![](https://cdn.prod.website-files.com/6659a155491a54a40551bd7f/66b488289750e3484d51bfb8_66b48746d60ac617f7d0651c_crab-title.png)

Paper link: [https://arxiv.org/abs/2407.01511](https://arxiv.org/abs/2407.01511)

The CAMEL framework ( [https://github.com/camel-ai](https://github.com/camel-ai)) developed by the CAMEL-AI community is one of the earliest open-source multi-agent projects based on large language models. Therefore, community members are researchers and engineers with rich research and practical experience in the field of agents.

In CRAB, the authors not only designed a network-based multi-environment architecture that enables agents to operate multiple devices simultaneously to complete tasks, but also proposed two new technologies to address the issues existing in current agent benchmarks: the graph evaluator and task synthesis. CRAB is not only a brand new benchmark tool but also provides an interaction protocol and its implementation between the environment and agents, which is expected to become an important foundation for agents in practical fields.
...

Copyright © 2024 Eigent AI - All Rights Reserved.

Schedule a chat
Output is truncated. View as a scrollable element or open in a text editor. Adjust cell output settings...
```

- **🛠️ 使用 CAMEL 的 RAG 和 Firecrawl 进行 Web 信息检索**
    

在本节中，我们将演示如何使用 Camel 的 RAG 模型从 URL 列表中检索相关信息。这对于聚合和分析来自多个来源的数据特别有用。

首先我们定义一个检索方法：

```Python
from camel.retrievers import AutoRetriever
from camel.toolkits import FunctionTool, SearchToolkit
from camel.types import ModelPlatformType, ModelType, StorageType
from camel.embeddings import SentenceTransformerEncoder

def retrieve_information_from_urls(urls: list[str], query: str) -> str:
    r"""根据给定的查询从 URL 列表中检索相关信息。

    此函数使用 `Firecrawl` 工具从提供的 URL 抓取内容，然后使用 CAMEL 的 `AutoRetriever` 根据查询从抓取的内容中检索最相关的信息。

    参数:
        urls (list[str]): 要抓取内容的 URL 列表。
        query (str): 用于搜索相关信息的查询字符串。

    返回:
        str: 根据查询检索到的最相关信息。

    示例:
        >>> urls = ["https://example.com/article1", "https://example.com/
        article2"]
        >>> query = "最新的人工智能进展"
        >>> result = retrieve_information_from_urls(urls, query)
    """
    aggregated_content = ''

    # 从每个 URL 抓取并聚合内容
    for url in urls:
        scraped_content = Firecrawl().scrape(url)
        aggregated_content += scraped_content["markdown"]

    # 设置一个带有本地存储和 Mistral AI 嵌入模型的向量检索器
    auto_retriever = AutoRetriever(
        vector_storage_local_path="local_data",
        storage_type=StorageType.QDRANT,
        embedding_model=SentenceTransformerEncoder(),
    )

    # 根据查询检索最相关的信息
    # 您可以根据需要调整 top_k 和 similarity_threshold 的值
    retrieved_info = auto_retriever.run_vector_retriever(
        query=query,
        contents=aggregated_content,
        top_k=3,
        similarity_threshold=0.5,
    )

    return retrieved_info
```

让我们通过收集有关 2024 年奥运会的一些信息来测试检索功能。第一次运行可能需要大约 50 秒，因为它需要构建本地向量数据库。

```Python
retrieved_info = retrieve_information_from_urls(
    query="哪个国家在2024年奥运会上获得了最多的金牌？",
    urls=[
        "https://www.nbcnews.com/sports/olympics/united-states-china-gold-medals-rcna166013",
    ],
)

print(retrieved_info)

>>>
{'Original Query': '哪个国家在2024年奥运会上获得了最多的金牌？', 'Retrieved Context': ['在2024年巴黎奥运会上，中国创下了有史以来最佳表现，与美国并列获得最多金牌。两国各获得40枚金牌，这是夏季奥运会上金牌数量首次出现平局。尽管如此，美国在奖牌总数上仍领先于中国，总共获得126枚奖牌，而中国获得91枚。\n\n[中国](https://sigma.world/zh-hant/news/remarkable-growth-china-lotter-industry-expected/) 在射击和跳水等项目上的强势表现最初使其领先于美国。然而，美国队在田径赛事中后来居上，最终在奖牌总数上超过中国。中国媒体和公众对这一卓越表现表示庆祝，认为这是国家日益强大和现代化的体现。\n\nMemories of #Paris2024 💙 - YouTube\n\nOlympics\n\n14.6M subscribers\n\n[Memories of #Paris2024 💙](https://www.youtube.com/watch?v=6c9hFGtSUF8)\n\nOlympics\n\nSearch\n\nInfo\n\nShopping\n\nTap to unmute', '[Watch on YouTube](https://www.youtube.com/watch?v=6c9hFGtSUF8 "Watch on YouTube")\n\n**_巴黎奥运会2024留念_**\n\n## 日本在巴黎奥运会上创下金牌新纪录\n\n日本在巴黎也有出色的表现，赢得20枚金牌——这是日本在海外奥运会上获得的最多金牌。这一成就超过了日本在2004年雅典奥运会上获得的16枚海外金牌的纪录，也是日本继2021年东京奥运会获得27枚金牌之后的第二高金牌总数。\n\n[日本](https://sigma.world/zh-hant/news/japan-sports-wagering-reaches-new-heights/) 的成功以摔跤等关键体育项目的精彩表现为亮点。木太郎在男子65公斤自由式摔跤中的胜利以及加上加贺美在女子76公斤自由式摔跤中的金牌是日本战役中的亮点之一，日本总共获得了45枚奖牌。\n\n## 韩国超出预期，取得了大量奖牌', '[韩国](https://sigma.world/zh-hant/news/paradise-co-profit-in1q-2024-up/) 以32枚奖牌，包括13枚金牌，令人惊讶。这是该国12年来首次在单届奥运会上超过30枚奖牌。韩国队在射击、击剑和射箭项目中的出色表现推动了成功。\n\n值得注意的是，韩国射箭选手在所有五个射箭项目中获得金牌，金优真成为韩国获得金牌最多的奥运选手，职业生涯获得五枚金牌。年轻运动员的成功，包括16岁的射击选手班孝珍，他赢得了韩国第100枚夏季奥运会金牌，是该国取得优异成绩的关键因素。\n\n## 菲律宾成为东南亚表现最佳的国家']}
```

- 📹 **使用 AgentOps 监控 AI 代理**
    

```Python
import agentops
agentops.init(default_tags=["CAMEL cookbook"])
```

CAMEL 的一个强大功能是它能够从文本数据构建和存储知识图谱。这很方便我们对数据中的关系进行高级分析和可视化。

首先我们定义一个函数用于处理输入文本以创建和提取节点和关系，并将其作为知识图谱添加到Neo4j数据库中。

```Python
from camel.storages import Neo4jGraph
from camel.loaders import UnstructuredIO
from camel.agents import KnowledgeGraphAgent

def knowledge_graph_builder(text_input: str) -> None:
    r"""从提供的文本构建并存储知识图谱。

    此函数处理输入文本以创建和提取节点和关系，
    然后将其作为知识图谱添加到Neo4j数据库中。

    参数：
        text_input (str): 用于构建知识图谱的输入文本。

    返回：
        graph_elements: 知识图谱代理生成的图形元素。
    """

    # 设置Neo4j实例
    n4j = Neo4jGraph(
        url="Your_URL",
        username="Your_Username",
        password="Your_Password",
    )

    # 初始化实例
    uio = UnstructuredIO()
    kg_agent = KnowledgeGraphAgent(model=model)

    # 从提供的文本创建一个元素
    element_example = uio.create_element_from_text(text=text_input, element_id="001")

    # 使用知识图谱代理提取节点和关系
    graph_elements = kg_agent.run(element_example, parse_graph_elements=True)

    # 将提取的图形元素添加到Neo4j数据库
    n4j.add_graph_elements(graph_elements=[graph_elements])

    return graph_elements
```

然后我们设置我们的RolePlaying,AI 代理在其中交互以使用各种工具完成任务。我们将指导助理代理对 2024 年巴黎奥运会的土耳其射击运动员进行全面研究。

![](https://fmhw1n4zpn.feishu.cn/space/api/box/stream/download/asynccode/?code=OTk3ZDcwZGI0ZmVjMDliMWVmMDJiNTZiM2Q4MTg1MDRfTG45bTl1aDcyRFp1QVF3YXdJRU9GWlp4UXNHUHlUM0tfVG9rZW46TmwzbGJiRHdOb3NBY0R4dGxpQWNFbnFQbkhoXzE3NDAzMjYxMDI6MTc0MDMyOTcwMl9WNA)

导入模块及定义我们的任务：

```Python
from typing import List

from colorama import Fore

from camel.agents.chat_agent import FunctionCallingRecord
from camel.societies import RolePlaying
from camel.utils import print_text_animated

task_prompt = """对2024年巴黎奥运会的土耳其射手进行全面研究，为我写一份报告，然后为报告创建知识图谱。
您应该首先使用搜索工具获取相关的URL，然后使用检索工具通过提供URL列表来获取检索到的内容，最后使用工具构建知识图谱以完成任务。
不要进行其他操作。"""
```

我们将为助理代理配置用于数学计算、Web 信息检索和知识图谱构建的工具。

```Python
retrieval_tool = FunctionTool(retrieve_information_from_urls)
search_tool = FunctionTool(SearchToolkit().search_duckduckgo)
knowledge_graph_tool = FunctionTool(knowledge_graph_builder)

tool_list = [
    retrieval_tool,
    search_tool,
    knowledge_graph_tool,
]

assistant_model_config = dict(
    tools=tool_list,
    temperature=0.0,
)

# 初始化RolePlaying
role_play_session = RolePlaying(
    assistant_role_name="CAMEL Assistant",
    user_role_name="CAMEL User",
    assistant_agent_kwargs=dict(
        model=model,
        tools=tool_list,
    ),
    user_agent_kwargs=dict(model=model),
    task_prompt=task_prompt,
    with_task_specify=False,
    output_language="中文"
)

print(
    Fore.GREEN
    + f"AI Assistant sys message:\n{role_play_session.assistant_sys_msg}\n"
)
print(Fore.BLUE + f"AI User sys message:\n{role_play_session.user_sys_msg}\n")

print(Fore.YELLOW + f"Original task prompt:\n{task_prompt}\n")
print(
    Fore.CYAN
    + "Specified task prompt:"
    + f"\n{role_play_session.specified_task_prompt}\n"
)
print(Fore.RED + f"Final task prompt:\n{role_play_session.task_prompt}\n")
```

开始我们的Agent交互。

**注意**：此会话大约需要 8 分钟。

```Python
n = 0
input_msg = role_play_session.init_chat()
while n < 20: # Limit the chat to 20 turns
    n += 1
    assistant_response, user_response = role_play_session.step(input_msg)

    if assistant_response.terminated:
        print(
            Fore.GREEN
            + (
                "AI Assistant terminated. Reason: "
                f"{assistant_response.info['termination_reasons']}."
            )
        )
        break
    if user_response.terminated:
        print(
            Fore.GREEN
            + (
                "AI User terminated. "
                f"Reason: {user_response.info['termination_reasons']}."
            )
        )
        break
    # Print output from the user
    print_text_animated(
        Fore.BLUE + f"AI User:\n\n{user_response.msg.content}\n",
        0.01
    )

    if "CAMEL_TASK_DONE" in user_response.msg.content:
        break

    # Print output from the assistant, including any function
    # execution information
    print_text_animated(Fore.GREEN + "AI Assistant:", 0.01)
    tool_calls: List[FunctionCallingRecord] = [
        FunctionCallingRecord(**call.as_dict())
        for call in assistant_response.info['tool_calls']
    ]
    for func_record in tool_calls:
        print_text_animated(f"{func_record}", 0.01)
    print_text_animated(f"{assistant_response.msg.content}\n", 0.01)

    input_msg = assistant_response.msg
```

