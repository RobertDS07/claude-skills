# claude-skills

Skills do [Claude Code](https://docs.claude.com/en/docs/claude-code) que eu uso no dia a dia.

| skill | o que faz |
|---|---|
| [`muse`](muse/SKILL.md) | assistente remoto pelo celular: executa uma tarefa no Chrome do mac (claude-in-chrome) enquanto eu acompanho pelo `/rc`, manda print nos marcos e para pra pedir o ok em login, compra, captcha ou envio de mensagem |

## como instalar

```bash
git clone https://github.com/RobertDS07/claude-skills.git ~/projects/claude-skills
ln -s ~/projects/claude-skills/muse ~/.claude/skills/muse
```

Depois, no Claude Code: `/muse <tarefa>`.

A `muse` assume um repositório de notas pessoais em `~/projects/brain` (perfil em `me/muse.md` e tarefas em
`muse/tarefas/`). Sem ele, a skill funciona, mas não guarda contexto entre conversas.
