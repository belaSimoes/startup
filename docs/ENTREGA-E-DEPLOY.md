# Fluxo Git e publicação

Repositório: https://github.com/belaSimoes/startup
Site publicado: https://belasimoes.github.io/startup/

## 1. Regra geral

Nenhuma alteração é feita diretamente na `main`. Cada tarefa do quadro vira uma issue, e cada issue é resolvida em uma branch própria, integrada por pull request.

## 2. Nomes de branch

| Prefixo | Uso | Exemplo |
| --- | --- | --- |
| `feat/` | funcionalidade nova | `feat/kanban` |
| `fix/` | correção de defeito | `fix/fechamento-html` |
| `docs/` | documentação | `docs/link-do-site` |

## 3. Ciclo de uma tarefa

1. Escolher a issue na coluna A fazer e movê-la para Em andamento.
2. Atualizar a `main` e criar a branch:

```bash
git switch main
git pull
git switch -c fix/nome-da-tarefa
```

3. Alterar os arquivos, conferir e commitar com mensagem que descreva o que mudou:

```bash
git status
git add arquivo-alterado
git commit -m "Descreve a alteração"
git push -u origin fix/nome-da-tarefa
```

4. Abrir o pull request para a `main`, escrevendo `Closes #número` na descrição para ligar o PR à issue. Mover o cartão para Em revisão.
5. Conferir as alterações do PR. Se estiver de acordo com o critério de aceite, fazer o merge.
6. O merge fecha a issue e o cartão vai para Concluído. Atualizar a cópia local:

```bash
git switch main
git pull
```

Para ver o histórico de branches e integrações:

```bash
git log --oneline --graph --all
```

## 4. Publicação (deploy)

O site é hospedado no GitHub Pages, configurado em Settings > Pages com Source "Deploy from a branch", branch `main`, pasta `/ (root)`.

Cada merge na `main` dispara uma nova publicação automática. O andamento aparece na aba Actions e o histórico na seção Deployments do repositório. A tarefa só é considerada publicada depois de abrir a URL pública e conferir a alteração.

O `index.html` fica na raiz do repositório e os caminhos de CSS, JavaScript e ícone são relativos, por isso funcionam no subdiretório `/startup/`. O arquivo `.nojekyll` faz o Pages servir os arquivos como estão. Não há backend para hospedar.

## 5. Entrega

- Link do repositório.
- Link do site publicado.
- Link do quadro Kanban no GitHub Projects.
- Histórico de branches, pull requests e commits.
- Planejamento e validação em `docs/`.

## Fontes

https://docs.github.com/pt/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
https://docs.github.com/pt/issues/planning-and-tracking-with-projects
