# Regras de FinOps para GitHub Actions (todos os agentes)

Valem para Claude, Codex, Copilot e qualquer agente que mexa em `.github/`.
Regras de PR, revisão cruzada e merge continuam em [AGENTS.md](../AGENTS.md).

## Ao criar ou mudar workflow

1. **Um workflow por finalidade.** Antes de criar um, veja se cabe como job ou passo de um que já existe (ex.: CI de PR fica todo em `ci.yml`).
2. **Gatilho mínimo.** PR em rascunho não roda; nada de `push` no master para repetir o que o PR já testou; agendamento só com frequência justificada em comentário.
3. **Cancelar o que ficou velho.** Todo workflow de PR declara `concurrency` por PR/branch com `cancel-in-progress: true`. Deploy e junção usam fila sem cancelar.
4. **`timeout-minutes` em todo job**, perto do tempo real (não deixe o padrão de 6 h).
5. **Pular trabalho inútil.** Mudança só de documentação não roda npm/testes; job que só vai sair sem fazer nada deve ser pulado com `if:` (máquina parada não gasta).
6. **Cache sempre.** `actions/setup-node` com `cache: npm`; `npm ci --ignore-scripts --no-audit --no-fund`.
7. **Artefato só se for lido**, com `retention-days: 1` (no máximo 7).
8. **Actions fixadas por SHA** com a versão em comentário; permissões mínimas em `permissions:`.
9. **`ubuntu-latest` padrão.** Nada de runner maior, macOS ou Windows sem pedido do Victor (custam várias vezes mais).

## No dia a dia

- Não reexecute verificação verde sem mudança; instabilidade: reexecutar só o job que falhou, uma vez.
- Espere CI e revisão com `.claude/esperar-pr.sh` (consulta barata à API), nunca com rotina agendada.
- Dependabot: agrupado (minor/patch num PR só), mensal, até 3 PRs abertos.
- Antes de propor workflow novo, diga no PR quantas rodadas por mês ele gera.
