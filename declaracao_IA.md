### Uso de inteligência artificial na Análise Léxica (Manuel)

**Modelos utilizados:** Claude Sonnet 5.5 (Anthropic) e ChatGPT (GPT-6, OpenAI).

**Etapas e finalidade:**

- **Definição formal e exemplos** (`docs/gramatica.md`: tokens, EBNF, precedência, tabela de
  transições e os 5 exemplos; `exemplos/*.ml`): o Claude gerou o rascunho inicial, que foi
  revisado por mim (Manuel).
- **Lexer e testes** (`src/lexer.py`, `tests/validos/test_lexer_valido.py` e
  `tests/invalidos/test_lexer_invalido.py`): gerados pelo Claude como apoio à geração do código
  Python e à estruturação das regras de reconhecimento de tokens; em seguida, executados e
  conferidos por mim.
- **Estudo dos conceitos:** o ChatGPT foi usado para estudar expressões regulares, AFN, AFD,
  construção dos subconjuntos e minimização.
- **Relatório (seção 2.1):** o ChatGPT auxiliou na revisão e organização do texto, e o Claude
  Sonnet 5.5 foi usado para revisar e enxugar o texto e gerar o arquivo
  `docs/relatorio_analise_lexica.md`; o conteúdo foi conferido contra `docs/gramatica.md` e
  `src/lexer.py`.

**Verificação:** a implementação foi submetida a testes automatizados com Pytest. Em 23/11, os
34 testes então disponíveis foram aprovados; em 27/11, com o trabalho do grupo integrado, a
suíte do projeto passou com 125 testes, 27 deles do lexer. O uso dessas ferramentas contribuiu
para o desenvolvimento e a compreensão dos conceitos estudados; entretanto, os resultados dos
testes não garantem a ausência de erros em todos os cenários possíveis.

### Uso de inteligência artificial na Análise Semântica (Davi)

**Ferramenta/modelo:** Claude, da Anthropic, via Claude Code (Claude Opus 5.5 na sessão de 22/11).

**Etapas em que foi usada:** divisão de tarefas do grupo (`docs/Tasks.md`), tabela de
símbolos e exceção `ErroSemantico` (`src/interpreter.py`), testes do interpretador,
revisão da definição formal e do lexer, atualização do cronograma e redação da
entrada no diário de bordo.

**Finalidade:** apoio na geração de código e testes, revisão do trabalho dos colegas e organização da documentação.

**O que foi aceito, reescrito ou descartado:** o código da tabela de símbolos e os
testes foram aceitos depois de revisão e da execução com Pytest (34 testes aprovados).
Da revisão dos itens a e b, aceitei as observações e deixei a padronização das
mensagens de erro para o catálogo do item (f). Os textos de documentação foram
revisados antes de cada commit.

### Uso de inteligência artificial na Análise Sintática (Alexandre)

<!-- Transcrito da entrada de 22/11 do diário de bordo. Alexandre: conferir e completar. -->

**Ferramenta/modelo:** Claude Opus 5.5 (Anthropic), via Claude Code.

**Etapas em que foi usada:** classes da AST (`src/ast_nodes.py`) e seus testes, parser
descendente recursivo (`src/parser.py`) e seus testes, conferência do trabalho contra o
enunciado e redação da entrada no diário de bordo.

**Finalidade:** geração de código e testes e revisão da documentação.

**O que foi aceito, reescrito ou descartado:** o código e o texto foram revisados antes do
registro. Foram corrigidos três erros da IA: os campos do `for` não seguiam os nomes do
item (d), o README não declarava a ferramenta de IA e o teste da AST dependia do parser.
