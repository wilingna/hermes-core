[English](README.md) · **中文**

> **已归档。** 不再更新。同样的思路用在了 [FLUX](https://github.com/wilingna/ai-content-pipeline) 里：每个 Agent 都交接结构化数据。

# Hermes Core

**Agent 之间，最容易在交接时掉东西。**

上一个 Agent 的输出，很少正好是下一个需要的。Hermes 夹在中间，把它整理成六部分：目标、受众、核心内容、结构、约束、下一步。

它就是一段 Prompt，加一个很小的 Python 文件。

## 用 Prompt

把 [`prompts/universal.md`](prompts/universal.md) 复制到任何对话里，末尾贴上一步的输出。

## 用代码

```bash
git clone https://github.com/wilingna/hermes-core
cd hermes-core
pip install -r requirements.txt
export OPENAI_API_KEY=sk-...        # 或 OPENROUTER_API_KEY
python hermes.py "上一步的输出" "下一步的目标"
```

## 什么时候不需要

一个 Agent 就能做完的事，用不上它。

---

和 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) 没有关系，那是一个完整的 Agent 框架。

---

## License

MIT

---

作者：[会灵那](https://github.com/wilingna)
