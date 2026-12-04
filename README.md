# PROFI Quiz Arena — Passa ou Repassa

Jogo de perguntas entre duas equipes, no estilo "Passa ou Repassa / Torta na Cara", feito para sala de aula de ensino técnico e profissionalizante.

**Jogar agora:** https://ffioravante.github.io/profi-quiz-arena/

![Tela inicial](docs/tela-inicial.jpg)

## Por que existe

Professores de cursos técnicos no Brasil (SENAI, escolas técnicas, ETECs, institutos federais) raramente têm verba para software educacional, e quase nada pronto existe em português para conteúdos como logística e PCP. Este jogo nasceu nas aulas de Logística e PCP do SENAI de Jaú (SP) e é usado com turmas reais.

Ele foi pensado para as condições reais de uma escola técnica:

- **Um arquivo só.** Abre com dois cliques, funciona **sem internet** e sem instalar nada.
- **Projetor ou lousa interativa.** Interface grande, atalhos de teclado, tela cheia.
- **Sem servidor e sem dados de aluno.** Tudo fica no navegador do professor (`localStorage`).

![Partida](docs/partida.jpg)

## O que vem pronto

- **325 perguntas em 5 temas:** Logística, PCP, Conhecimentos Gerais, Esportes e Entretenimento.
- **Formatos de pergunta:** alternativas (A B C D) ou abertas (resposta falada, com respostas aceitas cadastradas).
- **Modos de partida:** por pontos, por rodadas ou livre; tempo de resposta de 15 a 45 s.
- **Torta virtual** na tela, torta **de verdade** (o app anuncia) ou só quiz.
- **Coringa:** cada equipe pode consultar o time uma vez por partida.
- **Janela do apresentador:** o professor vê a resposta numa segunda tela enquanto a turma vê só a pergunta.
- **Folha do professor** para imprimir, com todas as perguntas e respostas.
- **Painel do professor:** cadastrar, importar e exportar perguntas em JSON, e exportar o resultado em planilha (CSV).

## Como usar

1. Baixe o `index.html` (ou o repositório inteiro) e abra no navegador. Também dá para jogar pelo link acima.
2. Clique em **JOGAR**, escolha temas e regras, e comece.
3. Para trocar as perguntas: botão **🔧 Professor** (senha padrão: `profi`).

> **Troque a senha padrão** em Professor → Regras → "Nova senha do professor". Ela só evita que alunos curiosos mexam nas perguntas. Não é uma proteção forte, porque o jogo roda inteiro no navegador.

## Bancos de perguntas (formato aberto)

O banco padrão está separado em [`bancos/padrao.json`](bancos/padrao.json), no mesmo formato que o painel importa:

```json
{
  "meta":  { "titulo": "Meu banco", "versao": "1.0", "autor": "Seu nome" },
  "temas": [ { "id": "logistica", "nome": "Logística", "cor": "#3FA9F5", "icone": "📦" } ],
  "perguntas": [
    {
      "id": "LOG-01",
      "tema": "logistica",
      "pergunta": "O que significa a sigla FIFO?",
      "alternativas": ["Primeiro que entra, primeiro que sai", "Último que entra, primeiro que sai", "..."],
      "correta": 0,
      "resposta": "Primeiro que entra, primeiro que sai (First In, First Out)",
      "aceitar": ["first in first out", "o mais antigo sai primeiro"],
      "explicacao": "No FIFO o lote que chegou antes é o primeiro a ser expedido."
    }
  ]
}
```

Qualquer professor pode montar um banco da sua área e importar pelo painel. **Bancos novos são muito bem-vindos** como contribuição: veja [CONTRIBUTING.md](CONTRIBUTING.md).

## Projetos relacionados

- [profi-gamification](https://github.com/FFioravante/profi-gamification): motor de gamificação sem dependências (pontos, XP, estrelas, combo, medalhas) usado nos jogos da PROFI Interactive Labs.

## Licença

[MIT](LICENSE). Use, adapte e distribua à vontade, inclusive em escolas e cursos pagos.

---

## English summary

**PROFI Quiz Arena** is a two-team classroom quiz game ("pass or pass back" / pie-in-the-face style) for vocational and technical education in Brazil. It is a single, offline-first HTML file built for projectors and interactive whiteboards, with no server and no student data. It ships with 325 Portuguese questions (logistics, production planning, general knowledge, sports, entertainment), a teacher panel to import and export question banks in an open JSON format, a presenter window, a printable answer sheet and CSV result export. Contributions of new question banks, for any subject, are welcome. MIT licensed.
