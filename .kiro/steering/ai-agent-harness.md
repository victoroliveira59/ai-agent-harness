---
inclusion: always
---

# AI Agent Harness no Kiro

Estas regras são obrigatórias para todo trabalho de software neste workspace. A fonte completa e autoritativa está em `rules/AGENTS.md`; este arquivo adapta o uso ao Kiro.

#[[file:rules/AGENTS.md]]

## Fluxo operacional no Kiro

- Para tarefas grandes que exigem o ciclo completo, execute `/workflow run` e escolha `ai-agent-harness`. O recipe encadeia os agentes Analista, Engenheiro, Tester, Revisor e Maestro.
- Workflows do workspace ficam em `.kiro/workflows/`; agentes do projeto ficam em `.kiro/agents/`. O recipe pede os dados da task e usa relatórios em `docs/agent-runs/<fase>/<task-id>/`.
- Os agentes customizados carregam este steering via `resources`; não presuma que Kiro o injeta automaticamente em agentes personalizados.
- Workflows são opt-in: habilite Workflows na configuração do workspace Kiro. O Kiro apresenta o plano para revisão antes de começar, conforme a versão e o cliente.
- Antes de iniciar, Maestro verifica o estado e DoR. Se faltarem `.ai/HARNESS.md`, `.ai/workflow-state.md` ou `.ai/tasks.md`, inicialize o Harness antes de alterar código de negócio.
- O recipe não substitui aprovações humanas. Decisões de negócio, stack inicial, custos, publicação, ações destrutivas ou bloqueios exigem intervenção do usuário.
- A regra de no máximo três rodadas de correção é refletida no loop do workflow. Se continuar reprovado, Maestro registra `BLOCKED` e interrompe o avanço.

## Modelo e consumo

Os perfis não fixam um modelo Kiro: cada agente herda o modelo da sessão, salvo configuração explícita no campo `model` do respectivo arquivo em `.kiro/agents/`. Assim, a equipe pode escolher modelos disponíveis na própria conta e controlar custo sem depender de nomes de modelos desatualizados.

