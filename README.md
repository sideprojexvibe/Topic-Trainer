<div align="center">

# Topic Trainer

**Type a subject. Get a knowledge base your Topic Model can use offline.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flet](https://img.shields.io/badge/UI-Flet-222222?style=flat-square)
![OpenRouter](https://img.shields.io/badge/API-OpenRouter-6467F2?style=flat-square)

</div>

---

Topic Trainer is a desktop app that creates the knowledge for a **Topic Model**: `.knowledge` sets, filled with `.topic` files.

> **Is it really a trainer?**
> Not technically. No model weights are trained here. A Topic Model gets what it knows from its `.topic` files, so giving it new knowledge means writing new files, and that is what this app does.

## How it works

1. **Choose your knowledge folder.** This is the root folder where all your sets are stored.
2. **Add your OpenRouter API key.** It is used to plan and write the files.
3. **Type a subject.** The app creates a `.knowledge` folder and a plan for it.
4. **Check the plan.** Press **Verify** to accept it, or **Replan** to get a new one.
5. **Create the topics.** Press **Create** on each topic you want, or **Remove** to drop it from the plan.

The API is only needed while creating. Finished files can be used offline.

## What it creates

```text
knowledge/
└── denmark.knowledge/
    ├── _plan.md
    ├── denmark_basics.topic
    └── denmark_danish_landscape.topic
```

| Item | What it is |
| --- | --- |
| `.knowledge` | A folder holding one complete set about a subject |
| `_plan.md` | The plan that the set's topics are written from |
| `.topic` | One specific part of the subject, in depth: the facts, plus the wording that helps the Topic Model answer naturally |

Every `.topic` file name starts with the name of its set, so topics from different sets never get mixed up.

A `.knowledge` set is just a folder, so you can zip it and share it.

## Getting started

You need Python and an [OpenRouter](https://openrouter.ai) API key.

```bash
pip install flet
python main.py
```

## Good to know

- Creating topics uses paid API calls, billed to your own OpenRouter account.
- Topics are written by AI. Check important facts before relying on them.
- Never commit your API key to the repository.
