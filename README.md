# AI Agent Harness

Plugin global do **Google Antigravity** que implementa a arquitetura multiagente determinística e agnóstica de stack para desenvolvimento de software com Clean Architecture.

## O que este Plugin inclui

1. **Regras Globais (`rules/AGENTS.md`)**:
   - Princípios do Harness (1 task por vez, DoR/DoD, evidência real obrigatória, ADRs, segurança OWASP e guardrail de 3 rodadas de correção).
   - Clean Architecture agnóstica de stack (`Domain <- Application <- Infrastructure` + `Presentation`).
   - Gatilho automático para perguntar a stack e rodar o bootstrap ao iniciar novos projetos.

2. **5 Agentes Especializados (`agents/`)**:
   - `maestro`: Orquestrador, máquina de estados e controle de DoR/DoD.
   - `analista`: Engenharia de requisitos, regras de negócio e critérios de aceite testáveis.
   - `engenheiro`: Implementação em Clean Architecture e testes unitários na stack escolhida.
   - `tester`: Execução empírica de testes automatizados e validação de bordas/invariantes.
   - `revisor`: Auditoria independente de diffs, arquitetura e segurança OWASP.

3. **5 Skills Operacionais (`skills/`)**:
   - `init-project`: Pergunta a stack tecnológica e faz o scaffold completo (`.ai/`, `.agents/`, `docs/`, `templates/`, `src/`, `tests/`, `AGENTS.md`, `SPEC.md`).
   - `maestro-orchestration`: Protocolo de abertura, delegação sequencial e limite de 3 iterações.
   - `execute-task`: Fluxo de execução para Analista e Engenheiro.
   - `validate-task`: Fluxo de validação para Tester e Revisor.
   - `release-project`: Checklist de 10 pontos para encerramento de fases e release.

## Configurar o modelo de cada agente

O modelo é definido individualmente no campo `model` do cabeçalho YAML de cada arquivo em `agents/`. Os valores aceitos pelo Antigravity são `flash`, `pro` e `inherit` (usa o modelo da conversa que chamou o agente). Edite somente o agente desejado; por exemplo:

```yaml
model: flash
```

### Configuração econômica recomendada

| Agente | Padrão | Motivo |
|---|---|---|
| Maestro | `flash` | Orquestra o fluxo e acompanha estados e entregas. |
| Analista | `flash` | Refina requisitos e critérios de aceite. |
| Engenheiro | `pro` | Implementação de código é a etapa que mais se beneficia de maior capacidade. |
| Tester | `flash` | Executa comandos de teste e organiza evidências. |
| Revisor | `flash` | Faz uma revisão independente com foco nos critérios e segurança. |

Essa configuração concentra o nível `pro` na implementação e mantém os demais agentes no nível mais econômico. Para priorizar ainda mais o custo, mude `agents/engenheiro.md` para `model: flash`. Para herdar o modelo escolhido na conversa em qualquer papel, use `model: inherit` naquele arquivo. Os agentes do plugin não controlam o modelo da conversa principal.

## Usar o Harness no Kiro

O diretório `.kiro/` contém uma adaptação para o Kiro: steering permanente, cinco agentes personalizados e um workflow reutilizável. Abra este repositório como workspace confiável no Kiro e habilite **Workflows** nas configurações do workspace. Em uma nova sessão, execute `/workflow run` e selecione `ai-agent-harness`; informe a task, fase, identificador e diretório de relatórios (por exemplo, `docs/agent-runs/phase-01/T01.01`).

O recipe segue o fluxo Analista → Engenheiro → Tester → Revisor, com Maestro controlando DoR/DoD e até três rodadas de correção. A configuração recomendada usa Claude Sonnet 5.5 para Maestro, Engenheiro e Revisor, e Claude Haiku 5.5 para Analista e Tester. Os modelos estão fixados por etapa em `modelId` no recipe, pois essa configuração tem precedência sobre o campo `model` dos agentes. Para ajustar custo ou capacidade, altere os `modelId` em `.kiro/workflows/ai-agent-harness.workflow.yaml` e mantenha os campos `model` dos agentes alinhados. Antes do primeiro uso, confirme que esses modelos aparecem em `/model` e peça ao Kiro para executar `validate_workflow` no recipe.

Consulte a documentação do Kiro sobre [workflows](https://kiro.dev/docs/workflows/), [criação de recipes](https://kiro.dev/docs/workflows/authoring/), [steering](https://kiro.dev/docs/steering/) e [agentes personalizados](https://kiro.dev/docs/custom-agents/).
