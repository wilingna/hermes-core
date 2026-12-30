**English** · [中文](README.zh-CN.md)

> **Archived.** No longer updated. The idea lives on in [FLUX](https://github.com/wilingna/ai-content-pipeline), where every agent hands over structured data.

# Hermes Core

**Agents drop things in the handoff.**

One agent's output is rarely what the next one needs. Hermes sits between them and turns it into six clear parts: goal, audience, core content, structure, constraints, next step.

It's one prompt and one small Python file.

## Use the prompt

Copy [`prompts/universal.md`](prompts/universal.md) into any chat and paste the previous output at the end.

## Use the code

```bash
git clone https://github.com/wilingna/hermes-core
cd hermes-core
pip install -r requirements.txt
export OPENAI_API_KEY=sk-...        # or OPENROUTER_API_KEY
python hermes.py "previous output" "next step goal"
```

## When to skip it

If one agent does the whole job, you don't need this.

---

Not related to [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), which is a full agent framework.

---

## License

MIT

---

Built by [Wiling](https://github.com/wilingna)
