# 人类反馈强化学习

| 中文翻译 | 翻译仓库 | 原书代码 | 
| - | - | - |
|[book-cn](https://jweihe.github.io/RLHF-book-Chinese/) |[github-cn](https://github.com/jweihe/RLHF-book-Chinese) | [code](https://github.com/natolambert/rlhf-book)|

# 知识
人类反馈强化学习（Reinforcement Learning from Human Feedback，RLHF）是一种将人类知识融入人工智能系统的技术手段。 RLHF最初被提出，主要是为了解决那些难以精确定义的复杂问题。 其早期应用多见于控制任务以及其他强化学习（RL）的传统领域。 随着ChatGPT的发布，以及大语言模型（LLMs）和其他基础模型的迅猛发展，RLHF逐渐成为业界关注的焦点。

RLHF的基本流程包含三个核心步骤： 
- 首先，训练一个能够理解并响应用户问题的语言模型
- 其次，收集人类偏好数据，用于训练反映人类偏好的奖励模型； 
- 最后，利用强化学习优化器，对语言模型进行优化，通过采样生成内容并根据奖励模型进行评分

RLHF已被成功应用于多个领域，随着技术的成熟，其复杂性也在不断提升。 早期RLHF的突破性实验包括：深度强化学习 [1]、文本摘要 [2]、指令跟随 [3]、网页信息解析问答 [4] 以及“对齐”（alignment）[5] 等。 下图总结了早期RLHF的基本流程（见图 1）


# QA
## 01.RLHF训练到底为模型带来了什么？ 