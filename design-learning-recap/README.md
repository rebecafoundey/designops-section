# Design Learning Recap

Skill para Claude que, ao final de uma atividade de design, escreve um recap de estudo profundo e crítico em português (PT-BR): contexto, racional de design, conceitos aplicados, impacto, análise crítica, defesa das decisões, referências, active recall e key takeaways. Também exporta o recap em PDF.

**Como acionar:** depois de terminar uma atividade, escreva "Design Learning Recap", "Learning Recap" ou "Recap de aprendizado".

> A skill foi escrita para a Rebeca e cita o nome dela. Para usar com outra pessoa, troque "Rebeca" pelo seu nome em `skills/design-learning-recap/SKILL.md`.

## Como instalar

### Claude.ai (web, desktop ou app)
1. Baixe a pasta `skills/design-learning-recap` (com o `SKILL.md` dentro) e compacte em um `.zip`.
2. Em Claude.ai, vá em **Settings → Capabilities → Skills** e faça upload do `.zip`.

### Claude Code
Copie a pasta da skill para a sua pasta de skills:

```bash
git clone https://github.com/rebecafoundey/designops-section
```

```bash
mkdir -p ~/.claude/skills && cp -r designops-section/design-learning-recap/skills/design-learning-recap ~/.claude/skills/
```

## Arquivos
- `skills/design-learning-recap/SKILL.md`: as instruções da skill.
- `.claude-plugin/plugin.json`: manifesto, para usar a pasta como plugin do Claude.
