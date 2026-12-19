# Design Learning Recap

A Claude skill that, once a design activity is finished, writes a deep, critical study recap of the work: context, design rationale, concepts applied, user and business impact, critical analysis, how to defend the decisions, references, active recall questions and key takeaways. It also exports the recap as a PDF.

**How to trigger it:** after you finish an activity, type "Design Learning Recap" or "Learning Recap".

Recaps are written in English by default; ask for another language if you prefer.

## How to install

### Claude.ai (web, desktop or mobile app)
1. Download the `skills/design-learning-recap` folder (with `SKILL.md` inside) and zip it.
2. In Claude.ai, go to **Settings → Capabilities → Skills** and upload the `.zip`.

### Claude Code
Copy the skill folder into your skills folder:

```bash
git clone https://github.com/rebecafoundey/designops-section
```

```bash
mkdir -p ~/.claude/skills && cp -r designops-section/design-learning-recap/skills/design-learning-recap ~/.claude/skills/
```

## Files
- `skills/design-learning-recap/SKILL.md`: the skill's instructions.
- `.claude-plugin/plugin.json`: manifest, so the folder can be used as a Claude plugin.
