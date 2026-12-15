# llm-learning-notes
## 《图解大模型：生成式AI原理与实战》
《Hands-On Large Language Models 动手操作大型语言》
- 第一章 何为语言模型
- 第十一章 训练和微调语言模型
  - 少样本分类setFit
  - 零样本分类
  - 在特定数据集上二次预训练Bert（基于公开Bert底座 和 领域数据集）
    - ①表示型模型Bert ②在公司数据集上继续预训练模型 ③ 在特定任务上微调模型
  - 命名实体识别
- 第十二章 微调生成模型 （监督微调 和 偏好调优）
  - LLM训练三步走：预训练、监督微调和偏好调优
  - 监督微调
  - 使用QLoRA进行指令微调
    - [「模型量化技术」可视化指南：A Visual Guide to Quantization](https://blog.csdn.net/Baihai_IDP/article/details/141421301)
    - 