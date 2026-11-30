# Orbe — espaço para o que importa

Startup fictícia de organização de tarefas para autônomos, freelancers e pequenos negócios. Projeto acadêmico individual de Isabela Cruz Simões.

## Site publicado

https://belasimoes.github.io/startup/

## Proposta

Problema: tarefas espalhadas em mensagens, anotações e memória dificultam a organização do trabalho autônomo.
Solução: um espaço visual para registrar próximos passos, acompanhar andamento e concluir entregas.
Público: profissionais que organizam sua própria rotina de trabalho.
Diferencial proposto: simplicidade e foco em uma primeira experiência sem cadastro.
Modelo de negócio hipotético: versão básica gratuita e, no futuro, assinatura para sincronização e colaboração. A versão atual não cobra, não vende e não possui essas funções futuras.

## Versão entregue

- Site responsivo de apresentação.
- Kanban com cadastro de tarefas, mudança de status e exclusão confirmada.
- Contador de tarefas concluídas.
- Armazenamento local no navegador, sem servidor ou conta.
- Navegação por teclado e mensagens de resultado acessíveis.

## Executar

Abra index.html no navegador ou acesse o site publicado. Não precisa de npm ou instalação de dependências. O fluxo de branches e a publicação estão descritos em docs/ENTREGA-E-DEPLOY.md.

## Estrutura

- index.html: conteúdo e estrutura.
- style.css: apresentação e responsividade.
- script.js: comportamento e armazenamento de tarefas.
- assets/favicon.svg: ícone do site.
- docs/PLANEJAMENTO.md: proposta, backlog, papéis, sprint e Kanban.
- docs/ENTREGA-E-DEPLOY.md: branches, commits e publicação no GitHub Pages.
- docs/VALIDACAO.md: checklist de validação e evidências.

## Limitações

Os dados ficam no navegador e não são compartilhados entre dispositivos. Limpar os dados do site pode removê-los. Se o armazenamento estiver bloqueado, o site avisa e funciona apenas durante a sessão. O produto não possui login, backend, pagamentos nem colaboração online.

## Gestão do trabalho

Execução individual com adaptação de práticas do Scrum: planejamento, acompanhamento diário, revisão e retrospectiva. O Kanban do desenvolvimento está no GitHub Projects: https://github.com/users/belaSimoes/projects/1 . Ele é separado do quadro demonstrativo do produto. Cada tarefa é uma issue, resolvida em uma branch própria e integrada por pull request.

## Autoria e apoio

Responsável: Isabela Cruz Simões. Código-base e documentação preparados com auxílio de IA; revisão, execução do fluxo Git, validação e publicação são etapas da atividade. Este material não comprova execução de reuniões, commits ou deploy que ainda não ocorreram.
