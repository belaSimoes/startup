# Validação do site publicado

Testes executados em 30/11/2026 no site publicado, depois da integração dos pull requests #8, #9 e #10.

- URL pública: https://belasimoes.github.io/startup/
- Navegador: Google Chrome 158, no Windows 11
- Forma de teste: as ações do quadro foram disparadas por script no próprio navegador, conferindo o resultado na página. Os tamanhos de celular e tablet foram simulados com larguras de 390 px e 768 px; não houve teste em aparelho físico.

## Checklist

- [x] Abrir o site e conferir título, textos e layout. Título "Orbe — espaço para o que importa", CSS e ícone carregados.
- [x] Testar navegação para A ideia, Como funciona e Experimentar. Os três links apontam para seções existentes.
- [x] Adicionar uma tarefa e conferir A fazer e o contador. Coluna passou a 1 e o progresso a "0 de 1 concluídas".
- [x] Rejeitar uma tarefa composta somente por espaços. Nenhuma tarefa criada; mensagem "Escreva uma tarefa antes de adicionar."
- [x] Mover tarefa para Em andamento e depois Concluído.
- [x] Conferir que o contador de concluídas acompanha a mudança. Progresso passou a "1 de 1 concluídas".
- [x] Recarregar a página e verificar que o quadro permanece salvo. A tarefa continuou em Concluído.
- [x] Cancelar uma exclusão e confirmar que a tarefa continua.
- [x] Confirmar a exclusão e conferir remoção e contador. Mensagem "Tarefa excluída."
- [x] Testar texto longo e acentos. Título de 100 caracteres com ç, ã, õ, é, í e ü gravado sem alteração e sem estourar o cartão.
- [x] Testar teclado. Link "Pular para o conteúdo" presente, 14 elementos alcançáveis por Tab e FAQ abrindo com Enter. O percurso completo por Tab em todos os controles não foi repetido manualmente.
- [x] Conferir em tela de celular e computador, sem conteúdo cortado. Em 390 px e 768 px o quadro e o topo ficam em uma coluna, sem rolagem horizontal.
- [x] Abrir o console do navegador e conferir ausência de erros. Nenhum erro ao usar o quadro.
- [x] Abrir a URL pública do GitHub Pages e repetir os testes principais. Todos os testes acima foram feitos na URL pública.

## Resultado

Problemas encontrados: o `index.html` não fechava a tag `<html>` (issue #1).
Correções realizadas: tag fechada no pull request #8; conferido que a versão publicada termina em `</html>`.
Resultado final: aprovado. Pendente para uma próxima rodada: teste em um celular de verdade.
