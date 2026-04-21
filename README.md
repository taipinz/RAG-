# RAG Challenge Winner Solution (本地复刻版)

> 📢 **复刻说明 (Fork Notice):** > 本项目是基于 [IlyaRice/RAG-Challenge-2](https://github.com/IlyaRice/RAG-Challenge-2) 的本地复刻版本。原仓库为 RAG Challenge 比赛的获胜方案。此仓库已迁移至本地，主要用于测试、学习 RAG 策略以及在本地环境的部署与二次开发。

**阅读关于原项目的更多信息：**
- 俄文博客: https://habr.com/ru/articles/893356/
- 英文博客: https://abdullin.com/ilya/how-to-build-best-rag/

本项目包含了 RAG Challenge 比赛中两个奖项提名的获胜解决方案。该系统在解答关于公司年度报告的问题上达到了 SOTA (State-of-the-Art) 的效果，主要结合了以下技术：

- 使用 Docling 进行自定义 PDF 解析
- 结合父文档检索 (Parent document retrieval) 的向量搜索
- 使用 LLM 重排序以提升上下文相关性
- 结合思维链 (Chain-of-thought) 推理的结构化输出提示词
- 用于多公司对比分析的查询路由 (Query routing)

## ⚠️ 免责声明 (原作者注)

这是为了打比赛写的代码——虽然有些粗糙，但确实有效。在深入研究前请注意：

- IBM Watson 集成无法使用（这是比赛专属的）
- 代码中可能存在一些不完善的地方和奇怪的临时解决方案 (workarounds)
- 没有测试用例，错误处理极少——请做好心理准备
- 你需要使用自己的 OpenAI/Gemini API 密钥
- PDF 解析极其依赖 GPU 加速（原作者使用的是 RTX 4090）

如果你在寻找可以直接用于生产环境的代码，这里并不是。但如果你想探索不同的 RAG 技术及其具体实现——欢迎体验！

## 🚀 快速开始

克隆并配置本地环境：
```bash
# 如果你已经克隆到本地，可以跳过第一步
git clone <你的本地或远程仓库地址>
cd RAG-Challenge-2

# 创建虚拟环境
python -m venv venv

# 激活虚拟环境 (Windows PowerShell)
venv\Scripts\Activate.ps1  
# (如果是 Linux/Mac，请使用: source venv/bin/activate)

# 安装依赖
pip install -e . -r requirements.txt
