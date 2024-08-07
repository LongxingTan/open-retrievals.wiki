
![logo](https://github.com/LongxingTan/open-retrievals/blob/master/docs/source/_static/logo.svg)

## 项目简介

Open-retrievals致力于文本向量与重排，赋能信息检索(Information retrieval)与检索生成(RAG).
- 提供全套向量微调工具，微调后模型方便Transformers, Langchain, LlamaIndex调用
- 提供全套重排微调工具，

## 中文文本向量与重排模型

向量
- BGE [论文](https://arxiv.org/pdf/2309.07597.pdf) [开源](https://github.com/FlagOpen/FlagEmbedding)
- m3e [开源](https://github.com/wangyuxinwhy/uniem)
- picolo [模型](https://huggingface.co/sensenova/piccolo-large-zh)
- GTE [论文](https://arxiv.org/abs/2308.03281)
- PEG [论文](https://arxiv.org/pdf/2311.11691.pdf)
- stella [博客](https://zhuanlan.zhihu.com/p/655322183)
- tao-8k [模型](https://huggingface.co/amu/tao-8k)

重排
- BGE 
- BCE
- alime-reranker-large-zh

## open-retrievals设计
embedding模型对于接收到的输入，encode函数转化为对应的文本向量。reranking接收到的文本对，compute_score函数输出对应文本对的排序分数；colbert这种既能用于embedding又能用于reranking的则兼有.
- embedding: forward + encode
- reranking: forward + compute_score


