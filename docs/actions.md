# Filas e custo do GitHub Actions

Cada workflow tem o próprio grupo de `concurrency` (regras em
[.github/AI_WORKFLOW_RULES.md](../.github/AI_WORKFLOW_RULES.md)):

| Workflow | Grupo | Comportamento |
|---|---|---|
| `ci.yml` (CI) | `ci-<PR>` | Envio novo no PR cancela a rodada antiga. Gitleaks + testes num job só; só documentação pula npm. Não roda em rascunho nem em push no master. |
| `saude.yml` | `saude-<agendamento>` | Disponibilidade de hora em hora; segurança ao vivo 1x/dia em cron próprio (9h07 UTC). |
| `publicar-gislane.yml` | `publicar-gislane` | Manual; fila sem cancelar. |
| `log-cloudflare.yml` | `log-cloudflare` (no job) | Só sobe máquina quando o build do Cloudflare falha. |
| `dependabot-juntar.yml` | `dependabot-juntar` (no job) | Uma junção por vez. |

Todo job tem `timeout-minutes`.

O workflow `dependabot-juntar.yml` roda quando uma verificação de PR do Dependabot termina (Actions por `workflow_run`, commit statuses por `status`); a última a terminar faz a junção. O GitHub não dispara workflow quando um app externo (como o Cloudflare) termina num commit que tem Actions; por isso, se só ele faltar, o job espera até 4 minutos por ele (e, passado esse prazo, o PR fica para reexecução manual do job). Só junta se toda atualização for minor/patch (pelo `update-type`; sem ele, pelo título "de A para B" de um PR de 1 dependência, sem salto de versão grande e, em 0.x, sem salto no número do meio) e toda verificação do commit tiver terminado com `success` (pulada ou neutra não vale). Como a junção usa o `GITHUB_TOKEN`, ela não dispara workflows de push: a atualização vai ao ar junto com o próximo merge normal.

Referência: https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions#concurrency
