# Planejamento da startup Orbe

## Equipe

O projeto é individual. A única integrante é Isabela Cruz Simões (belaSimoes no GitHub), que acumula as funções abaixo. Por isso todas as issues têm a mesma responsável, e a divisão do trabalho é feita por função e por tarefa, não por pessoa.

| Função | Responsabilidade | Tarefas da Sprint 1 |
| --- | --- | --- |
| Produto | Definir público, problema, proposta e prioridades do backlog | #6 e #7 (backlog) |
| Facilitação do processo | Organizar o quadro, acompanhar impedimentos e limitar o trabalho em andamento | #5 e #13 |
| Desenvolvimento | Alterar HTML, CSS e JavaScript em branches e integrar por pull request | #1 |
| Qualidade e publicação | Validar o funcionamento, publicar e documentar | #2, #3 e #4 |

Não há integrantes fictícios nem reuniões de equipe simuladas: o acompanhamento diário é um registro individual.

## Quadro Kanban

Quadro no GitHub Projects: https://github.com/users/belaSimoes/projects/1

Colunas: A fazer, Em andamento, Em revisão e Concluído. Cada cartão é uma issue do repositório, com critério de aceite e branch indicados na descrição.

- A fazer: tarefa ainda não iniciada.
- Em andamento: há uma branch em desenvolvimento para a tarefa.
- Em revisão: o pull request está aberto, aguardando conferência.
- Concluído: o pull request foi integrado à `main` e o critério de aceite foi conferido.

Limite de trabalho em andamento: uma tarefa por vez.

## Entrega inicial (antes do quadro)

A primeira versão do site (estrutura, visual, Kanban local e publicação no GitHub Pages) foi enviada em 22/10/2026 diretamente na `main`, sem branches nem quadro. A partir da Sprint 1, toda alteração segue o fluxo descrito em docs/ENTREGA-E-DEPLOY.md.

## Sprint 1 — 30/11/2026 a 04/12/2026

Objetivo: aplicar o fluxo de branches e pull requests, organizar o quadro Kanban e validar o site publicado.

| Issue | Tarefa | Branch | Pull request | Responsável | Situação em 30/11 |
| --- | --- | --- | --- | --- | --- |
| #1 | Fechar a tag html da página inicial | fix/fechamento-html | #8 | Isabela | Concluído |
| #2 | Registrar no README o endereço do site publicado | docs/link-do-site | #9 | Isabela | Concluído |
| #3 | Atualizar o roteiro com o fluxo real de branches e deploy | docs/fluxo-git | #10 | Isabela | Concluído |
| #4 | Validar o site publicado e preencher o checklist | docs/validacao | #11 | Isabela | Concluído |
| #5 | Atualizar o planejamento: equipe, sprint e quadro | docs/planejamento, docs/equipe-e-papeis | #12, #14 | Isabela | Concluído |
| #13 | Fazer a revisão e a retrospectiva da Sprint 1 | docs/retrospectiva-sprint-1 | — | Isabela | A fazer |

## Backlog do produto

Itens ainda sem sprint, na coluna A fazer:

| Issue | Tarefa |
| --- | --- |
| #6 | Permitir editar o título de uma tarefa |
| #7 | Mover tarefas arrastando entre as colunas |

## Práticas de Scrum adaptadas

- Planejamento: escolher o objetivo e as tarefas da sprint (milestone "Sprint 1" no repositório).
- Acompanhamento diário: registrar o que foi feito, o próximo passo e os impedimentos.
- Revisão: conferir a versão publicada contra os critérios de aceite.
- Retrospectiva: registrar o que funcionou, o que dificultou e uma melhoria para a próxima sprint.

### Registro diário

**30/11/2026**
Concluído: quadro Kanban criado; issues #1 a #7 abertas; issues #1 a #4 resolvidas em branches próprias e integradas por pull request; site validado na URL pública.
Próximo passo: fazer a revisão e a retrospectiva da sprint (issue #13).
Impedimentos: nenhum.

### Retrospectiva — preencher ao encerrar a sprint

O que funcionou:
O que dificultou:
O que mudaria na próxima sprint:

## Definition of Done

Uma tarefa está concluída quando a alteração foi commitada em uma branch própria, conferida no pull request, integrada à main, verificada na URL pública e atualizada no quadro.
