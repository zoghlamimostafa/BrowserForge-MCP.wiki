# Skills

A skill is a folder with a `SKILL.md` (and optional ready-made workflows). No code: agents read it.

```bash
browserforge skill new my-skill
browserforge skill add ./my-skill
browserforge skill list
```

* A skill tells an agent which BrowserForge tools to use and what to check, for a kind of task.
* It **cannot** skip approvals or add permissions; it is guidance.
* Flows become skills with `flow_to_skill` ([[Flows]]).
* Reference skill: [`skills/job-apply`](https://github.com/zoghlamimostafa/BrowserForge-MCP/tree/main/skills/job-apply) (applications answered only from your own profile, with you pressing the final submit).
* A shared library of skills is on the [[Vision-and-Roadmap|roadmap]] ([issue #8](https://github.com/zoghlamimostafa/BrowserForge-MCP/issues/8)).

Guide: [docs/SKILLS.md](https://github.com/zoghlamimostafa/BrowserForge-MCP/blob/main/docs/SKILLS.md).
