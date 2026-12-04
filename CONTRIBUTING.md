# Como contribuir

Obrigado pelo interesse! O jeito mais útil de ajudar é **enviar um banco de perguntas** da sua área. Não precisa saber programar.

## Enviar um banco de perguntas

1. Copie [`bancos/padrao.json`](bancos/padrao.json) como modelo.
2. Crie um arquivo novo em `bancos/`, com nome curto e sem acento. Exemplos: `seguranca-do-trabalho.json`, `qualidade-5s.json`, `eletrica-basica.json`.
3. Preencha `meta` (título, versão, seu nome), `temas` e `perguntas`.
4. Teste: abra o jogo, vá em **🔧 Professor → 📥 Importar JSON** e cole o conteúdo.
5. Abra um Pull Request. Se preferir, abra uma Issue e anexe o arquivo.

### Regras para as perguntas

- **Uma resposta certa por pergunta**, sem ambiguidade.
- `correta` é a posição da alternativa certa, **começando do zero** (0 = A, 1 = B...).
- Preencha `explicacao` com uma frase curta dizendo **por que** a resposta está certa. É o que transforma o jogo em aula.
- Use `aceitar` para as respostas faladas que também devem valer nas perguntas abertas.
- `id` único, no padrão `SIGLA-NN` (ex.: `SEG-01`).
- Conteúdo original ou de domínio público. Não copie perguntas de livros, apostilas ou provas protegidas.

## Outras contribuições

- **Correção de pergunta:** abra uma Issue com o `id` (aparece na tela, ex.: `#PCP-07`) e a correção.
- **Tradução** (espanhol, inglês): bem-vinda. Abra uma Issue antes para combinarmos o formato.
- **Bugs e melhorias:** abra uma Issue dizendo o navegador, o que fez e o que aconteceu.

O jogo é um arquivo único de propósito (funciona offline, com dois cliques). Mudanças no código devem manter isso.
