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
- **Vídeo e estudo:** o Claude Sonnet 5.5 foi usado para montar o roteiro de falas e o modelo
  de slides do vídeo e para explicações de estudo para a arguição, inclusive sobre a seção 2
  (fundamentação teórica) do `docs/relatorio_pesquisa_e_fundamentacao.md`, cujo texto foi
  redigido pelo Davi com o Claude Opus 5.5. Conferi por mim o Exemplo 1 (BOM) da pergunta de
  pesquisa.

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

**Ferramenta/modelo:** Claude Opus 5.5 (Anthropic), via Claude Code, de 22 a 29/11/2026, e
via chat do Claude na montagem do relatório final, em 29/11/2026.

**Etapas e finalidade de uso em cada uma:**

| Etapa | Finalidade |
|---|---|
| Classes da AST (`src/ast_nodes.py`) e testes (`tests/validos/test_ast.py`) | Geração do código e dos testes a partir da EBNF de `docs/gramatica.md` |
| Parser descendente recursivo (`src/parser.py`) e testes (`tests/validos/test_parser_valido.py`, `tests/invalidos/test_parser_invalido.py`) | Geração do código, com um método por produção da EBNF, e dos testes válidos e inválidos |
| Integração do parser com o interpretador | Criação da função `parse(tokens)`, usada pelo `python -m src.interpreter`, e ajuste do teste do `programa_invalido.ml` |
| `README.md` | Inclusão dos comandos de execução do parser e do interpretador |
| Revisão dos itens a e b | Apoio na conferência da gramática, do lexer e da seção léxica do relatório, executando o lexer em cada caso descrito |
| Seções 2.2 e 2.3 do relatório (`docs/relatorio_sintatica_e_ast.md`) | Apoio na redação e geração das árvores e das mensagens de erro com o próprio parser |
| Verificação do projeto | Conferência do repositório contra o enunciado e execução dos testes num clone limpo do GitHub |
| Diário de bordo e `docs/Tasks.md` | Apoio na redação dos registros; conteúdo conferido por mim |
| Montagem do relatório final (`docs/relatorio.pdf`), no chat do Claude | Apoio na junção das seções em um único documento |
| Conferência do relatório final e do roteiro do vídeo, no Claude Code | Conferência dos dados citados (contagens de testes, mensagens de erro, commits) e das falas contra o código |

**O que foi meu:** o código partiu da EBNF definida pelo grupo; conferi o resultado contra o
enunciado, pedi a verificação linha a linha do texto do relatório contra o código e revisei cada
alteração antes de enviá-la por pull request. O código gerado foi executado e testado antes de cada
commit (125 testes aprovados), e os textos foram lidos e ajustados antes do registro.

**O que foi aceito, reescrito ou descartado:**
- **Aceito:** a estrutura do parser, com um método por produção, e os testes de precedência e
  associatividade (`1 + 2 * 3`, `(1 + 2) * 3`, `a - b - c`), que confirmaram a tabela da gramática.
- **Reescrito:**
  - os campos do `For` usavam `inicio` e `passo` e passaram a `inicializacao` e `atualizacao`,
    como pede o item (d): a IA tinha seguido só a gramática, sem a especificação da AST;
  - o teste da AST dependia do parser e foi separado, porque a AST não depende do parser (o
    parser é que depende dela);
  - o teste do `programa_invalido.ml` fixava o erro na linha 3 e foi ajustado para a linha 7: o
    lexer calcula linha e coluna sobre o texto inteiro, comentários incluídos;
  - no texto do relatório, um trecho de código diferente do real, ASTs chamadas só de "árvores
    sintáticas" e uma afirmação sem demonstração foram corrigidos depois da verificação contra o código.
- **Descartado:** a versão do README gerada pela IA, substituída pela versão do grupo, que já
  cobria requisitos, execução e estrutura; dela ficaram só os comandos do parser e do interpretador.
