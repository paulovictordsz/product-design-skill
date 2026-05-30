# product-design — Skill de Product Design + Orquestração de Entrega para Claude Code

Uma skill do [Claude Code](https://claude.com/claude-code) que faz o Claude atuar como **product designer + orquestrador de entrega**: pega um projeto do briefing até um produto **funcionando, testado e documentado**, conduzindo o trabalho em fases com checkpoints e mantendo todo o estado em arquivos `docs/` — pra você poder **interromper e retomar** ou **rodar vários agentes em paralelo**.

## Como funciona

Ao acionar, a skill conduz **5 fases**, sempre pedindo seu sign-off antes de avançar:

| Fase | O que acontece | Artefato gerado |
|------|----------------|-----------------|
| **1 · Intake** | Lê todo o projeto, entende a stack e o Design System; pede o PRD/histórias | `docs/brief.md`, `docs/STATE.md` |
| **2 · Discovery** | Modo product designer: mapeia o fluxo, questiona lacunas, alinha o Design System | `docs/discovery.md` |
| **3 · Planning** | Quebra o trabalho em **janelas de contexto** (retomáveis/paralelizáveis); define backend real vs. fake API | `docs/plans/NN-*.md` |
| **4 · Execution** | Constrói plano a plano, com testes e documentação de handoff por etapa | `docs/tests/NN-*.md` |
| **5 · Completion** | Verifica antes de declarar pronto e consolida onde está tudo / como rodar | `docs/STATE.md` atualizado |

O `docs/STATE.md` é o **ponto de retomada**: qualquer agente (ou você, dias depois) lê esse arquivo e continua exatamente de onde parou.

### Não reinventa a roda

Em vez de duplicar processo, a skill **delega** para outras skills do ecossistema quando elas existem: `brainstorming` (discovery), `writing-plans` (planejamento), `executing-plans` / `subagent-driven-development` (execução), `test-driven-development` (testes), `verification-before-completion` (conclusão), `using-git-worktrees` (isolamento paralelo).

## Instalação

Clone direto na pasta de skills do Claude Code:

```bash
git clone https://github.com/paulovictordsz/product-design-skill.git ~/.claude/skills/product-design
```

> A skill fica disponível globalmente, em qualquer projeto.

## Uso

No início de um projeto, digite o slash command:

```
/product-design
```

Opcionalmente já passe o contexto:

```
/product-design vamos começar um app de tracker de hábitos; segue o PRD: ...
```

A skill também dispara sozinha quando você pede pra "começar um projeto", "agir como product designer" ou manda um PRD/histórias de usuário no kickoff.

## Arquivos

- `SKILL.md` — a skill (workflow das 5 fases, regras de gate, red flags)
- `templates.md` — skeletons dos artefatos `docs/`
- `README.md` — este arquivo

## Licença

MIT.
