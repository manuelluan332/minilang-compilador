# Divisão de Tarefas — Projeto Unidade II (MiniLang)

**Disciplina:** Linguagens Formais e Compiladores
**Repositório:** minilang-compilador

## Integrantes

| Sigla | Integrante | Frente principal |
|---|---|---|
| **AL** | Alexandre Afonso Silva Virgens | Análise sintática (parser + AST) |
| **DA** | Davi Santana Loz | Análise semântica (interpretador + erros) |
| **MA** | Manuel Luan Santos Assis | Definição formal + análise léxica |

### Regras de trabalho

1. **Cada um implementa a sua frente e revisa a de outro colega.** Na arguição, que é individual, qualquer integrante pode ser perguntado sobre qualquer parte. Por isso todo item tem um responsável **e** um revisor.
2. **Cada um escreve os testes do próprio módulo** e a seção do relatório correspondente.
3. **Um commit por fase, feito pelo próprio responsável.** O histórico do Git é evidência de quem fez o quê (item g).
4. **O uso de IA em cada tarefa é registrado** no diário de bordo, na coluna "IA" abaixo e no `declaracao_IA.md`.

---

## Itens do enunciado

Status: ⬜ não iniciado · 🟡 em andamento · 🔍 em revisão · ✅ concluído


### Item a — Definição formal da linguagem (1,0)
| Tarefa | Arquivo | Responsável | Revisor | Status | IA usada? | Commit |
|---|---|---|---|---|---|---|
| Alfabeto, EBNF, tabela de precedência/associatividade | `docs/gramatica.md` | MA | AL | ✅ | Sim (Claude Sonnet 5.5, rascunho) | `0203694` |
| 5 exemplos comentados (válido + inválido léxico/sintático/semântico) | `docs/gramatica.md` | MA | DA | ✅ | Sim (Claude Sonnet 5.5, análise da documentação) | `0203694` |
| Programa válido com while e for | `exemplos/programa_valido.ml` | MA | DA | ✅ | Sim (ChatGPT, apoio e revisão) | `c48e250` |
| Programa inválido com laço mal formado | `exemplos/programa_invalido.ml` | MA | AL | ✅ |	Sim (ChatGPT, apoio e revisão) | `c48e250` |
| Fechar as decisões em aberto (`/* */`, comparação não associativa, sem menos unário) | `docs/gramatica.md` | **Todos** | — | ✅ (implementadas e testadas; registradas em `gramatica.md`) | Sim (Claude Sonnet 5.5 e ChatGPT, revisão) | `c48e250`, `eb2e406`, f0d349e |

### Item b — Lexer (1,0)
| Tarefa | Arquivo | Responsável | Revisor | Status | IA usada? | Commit |
|---|---|---|---|---|---|---|
| Implementação do lexer | `src/lexer.py` | MA | AL | ✅ | Sim (Claude Sonnet 5.5,apoio nos teste)|`c48e250` |
| Tabela de tokens e tabela de transições (seção "Lexer") | `docs/gramatica.md` | MA | AL | ✅ | Sim  (Claude Sonnet 5.5,analise da documentação )| `0203694` |
| Testes válidos | `tests/validos/test_lexer_valido.py` | MA | DA | ✅ | Sim (Claude Sonnet 5.5, apoio nos testes) | `c48e250` |
| Testes inválidos (`@`, `1x`, comentário não fechado) | `tests/invalidos/test_lexer_invalido.py` | MA | DA | ✅ (resultado esperado listado no topo do arquivo) | Sim (Claude Sonnet 5.5, apoio nos testes) | `c48e250`, f0d349e |
| Relatório: seção "Análise léxica" (ER → AFN → AFD → lexer) | `docs/relatorio.pdf` | MA | AL | ✅ (texto final em `docs/relatorio_analise_lexica.md`) | Sim (ChatGPT e Claude Sonnet 5.5, apoio na documentação) | `c48e250`, `3a541fd`, `b29d2a0` |


### Item c — Parser descendente recursivo (1,0)
| Tarefa | Arquivo | Responsável | Revisor | Status | IA usada? | Commit |
|---|---|---|---|---|---|---|
| Implementação do parser | `src/parser.py` | AL | MA | ✅ | Sim (Claude Opus 5.5, Claude Code, geração do código) | `165eaa6` (PR #5) |
| Testes válidos (incluindo while e for) | `tests/validos/test_parser_valido.py` | AL | MA | ✅ | Sim (Claude Opus 5.5, Claude Code, geração dos testes) | `165eaa6` |
| Testes inválidos (incluindo laço mal formado) | `tests/invalidos/test_parser_invalido.py` | AL | MA | ✅ (resultado esperado listado no topo do arquivo) | Sim (Claude Opus 5.5, Claude Code, geração dos testes) | `165eaa6`, f0d349e |
| Relatório: árvores de `1+2*3`, `(1+2)*3`, while e for, mais a justificativa formal | `docs/relatorio_sintatica_e_ast.md` → `relatorio.pdf` | AL | DA | ✅ (revisado por DA em 28/11; árvores concretas de while e for acrescentadas) | Sim (Claude Opus 5.5, Claude Code, redação) | `3f1dc12`, f0d349e |
| Relatório: comparação com outra técnica (LL(1) com tabela / LR) | `docs/relatorio_sintatica_e_ast.md` → `relatorio.pdf` | AL | MA | ✅ | Sim (Claude Opus 5.5, Claude Code, redação) | `3f1dc12` |

### Item d — AST (1,0)
| Tarefa | Arquivo | Responsável | Revisor | Status | IA usada? | Commit |
|---|---|---|---|---|---|---|
| Classes da AST (incluindo While e For) — **fazer primeiro, porque o interpretador depende delas** | `src/ast_nodes.py` | AL | DA | ✅ | Sim (Claude Opus 5.5, Claude Code, geração do código) | `0ba5ceb` |
| Testes da AST (`1+2*3`, for com 3 cláusulas) | `tests/validos/test_ast.py` | AL | DA | ✅ | Sim (Claude Opus 5.5, Claude Code, geração dos testes) | `0ba5ceb` |
| Relatório: diagrama da AST e justificativa árvore concreta × AST | `docs/relatorio_sintatica_e_ast.md` → `relatorio.pdf` | AL | DA | ✅ (revisado por DA em 28/11; diagrama em caixas acrescentado) | Sim (Claude Opus 5.5, Claude Code, redação) | `3f1dc12`, f0d349e |

### Item e — Interpretador (1,0)
| Tarefa | Arquivo | Responsável | Revisor | Status | IA usada? | Commit |
|---|---|---|---|---|---|---|
| Tabela de símbolos (inserção e busca) | `src/interpreter.py` | DA | AL | ✅ | Sim (Claude, Claude Code, apoio no código) | `68c22e0` |
| Interpretador sobre a AST (incluindo while e for) | `src/interpreter.py` | DA | AL | ✅ | Sim (Claude Opus 5.5, Claude Code, geração do código e dos testes) | `3f80cd1`, `531046a` |
| Testes válidos | `tests/validos/test_interpreter_valido.py` | DA | MA | ✅ | Sim (Claude Opus 5.5, Claude Code, geração do código e dos testes) | `68c22e0`, `3742f56`, `3f80cd1` |
| Testes inválidos (condição não booleana, variável não definida, inclusive variável de controle de laço) | `tests/invalidos/test_interpreter_invalido.py` | DA | MA | ✅ | Sim (Claude Opus 5.5, Claude Code, geração do código e dos testes) | `68c22e0`, `3742f56`, `3f80cd1`, `531046a` |
| Relatório: tabela de símbolos, semântica operacional e justificativa | `docs/relatorio_semantica_e_erros.md` → `relatorio.pdf` | DA | AL | ✅ (texto final em `docs/relatorio_semantica_e_erros.md`; entra no PDF na montagem final) | Sim (Claude Opus 5.5, Claude Code, redação) | `3f80cd1` |

### Item f — Catálogo de erros (1,0)
| Tarefa | Arquivo | Responsável | Revisor | Status | IA usada? | Commit |
|---|---|---|---|---|---|---|
| Padronizar as mensagens de erro (linha/coluna) nas três fases | `src/*.py` | DA | Todos | ✅ (as três fases no formato "Erro <fase> na linha X, coluna Y:", conferido em 26/11) | Sim (Claude Opus 5.5, Claude Code, geração do código e dos testes) | `3f80cd1`, `165eaa6` |
| Catálogo: tabela com mensagem, causa e exemplo (≥3 por categoria) | `docs/relatorio_semantica_e_erros.md` → `relatorio.pdf` | DA | MA | ✅ (17 exemplos executados e conferidos em 26/11; entra no PDF na montagem final) | Sim (Claude Opus 5.5, Claude Code, redação) | `3f80cd1`, `531046a` |
| Comentário com o resultado esperado no topo de cada teste inválido | `tests/invalidos/` | Cada dono do arquivo | DA | ✅ (os quatro arquivos listam cada caso e a mensagem esperada) | Sim (Claude Opus 5.5, Claude Code) | `c48e250`, `165eaa6`, `3f80cd1`, f0d349e |
| Justificativa da estratégia de recuperação/diagnóstico | `docs/relatorio_semantica_e_erros.md` → `relatorio.pdf` | DA | AL | ✅ (texto final em `docs/relatorio_semantica_e_erros.md`; entra no PDF na montagem final) | Sim (Claude Opus 5.5, Claude Code, redação) | `3f80cd1` |

### Item g — Testes, diário e relatório (1,0)
| Tarefa | Arquivo | Responsável | Revisor | Status | IA usada? | Commit |
|---|---|---|---|---|---|---|
| Testes de laço: executa 0, 1 e N vezes; for alterando a variável de controle | `tests/validos/test_lacos.py` | DA | AL | ✅ | Sim (Claude Opus 5.5, Claude Code, geração do código e dos testes) | `3f80cd1` |
| Laço infinito com limite de iterações | `tests/invalidos/test_laco_infinito.py` | DA | MA | ✅ | Sim (Claude Opus 5.5, Claude Code, geração do código e dos testes) | `3f80cd1` |
| Diário de bordo (cada um registra a própria entrada) | `docs/diario_de_bordo.md` | **Todos** | — | 🟡 (em dia até 28/11; segue até a entrega) | | `fd6ed77`, `c4c0689`, `eb2e406`, `553dd0d`, `3f80cd1`, `acc205f`, `2e4e2cd`, `531046a`, `b29d2a0`, f0d349e |
| Relatório: pergunta de pesquisa + 3 a 4 exemplos de acerto/falha da IA (cada um traz pelo menos 1) | `docs/relatorio_pesquisa_e_fundamentacao.md` → `relatorio.pdf` | **Todos** | — | ✅ (4 exemplos: MA conferiu o 1; o 2 bate com a declaração do AL; 3 e 4 de DA) | Sim (Claude Opus 5.5, Claude Code, redação) | `506e51a`, `ff026b5`, a commitar |
| Relatório: fundamentação teórica | `docs/relatorio_pesquisa_e_fundamentacao.md` → `relatorio.pdf` | MA | Todos | ✅ (texto redigido por DA; MA estudou a seção para a arguição) | Sim (Claude Opus 5.5, Claude Code, redação) | `506e51a`, a commitar |
| Montagem final do PDF (2 a 3 páginas na parte de análise) | `docs/relatorio.pdf` | AL | Todos | ✅ (3 páginas: seções 1 a 4, conferidas contra o código em 29/11) | Sim (Claude Opus 5.5: chat do Claude, junção das seções; Claude Code, conferência contra o código) | `02a7128` |

### Item h — Vídeo e arguição (1,0)
| Tarefa | Responsável | Status |
|---|---|---|
| Visão geral da arquitetura (fases e dependências) | MA | ⬜ |
| Demo sem cortes: `programa_valido.ml` e `programa_invalido.ml` | DA | ⬜ |
| Trecho gerado por IA (aceito, reescrito ou descartado) e o conceito teórico envolvido | AL | ✅ (gravado; `docs/apresentacao.mp4`, `02a7128`) |
| Gravação/edição e entrega em `docs/apresentacao.mp4` ou link no README | **Todos** (todos falam e aparecem) | ✅ (edição das gravações num único vídeo: AL; `docs/apresentacao.mp4`, 4 min 43 s, `02a7128`) |
| Ensaio da arguição: cada um explica o módulo que **revisou** | **Todos** | ⬜ |

### Itens gerais
| Tarefa | Arquivo | Responsável | Status |
|---|---|---|---|
| README: como executar, integrantes, ferramenta de IA | `README.md` | AL | ✅ (comandos do parser e do interpretador em `5534629`, PR #5; o vídeo está em `docs/apresentacao.mp4`, então não precisa de link) |
| Declaração de IA: ferramenta/modelo, etapas e finalidade | `declaracao_IA.md` | **Todos** (cada um declara o próprio uso) | ✅ (MA, DA e AL; seção do AL completada em `97ae600`, PR #9) |
| Dependências (pytest) | `requirements.txt` | MA | ✅ `b37aad9` |
| Postar o link do repositório no Teams (obs. 9: só quem posta recebe nota) | — | **Todos** (cada um posta o seu) | ⬜ |
| Definir quem escreve a resposta à pergunta de pesquisa (síntese dos exemplos de IA de cada um) | `docs/relatorio.pdf` | **Todos** | ✅ (DA, em `docs/relatorio_pesquisa_e_fundamentacao.md`) |
| Confirmar com a professora se o limite de 2 a 3 páginas vale para o relatório inteiro | `docs/relatorio.pdf` | **Todos** | ⬜ |

---

## Cronograma

A apresentação foi remarcada para **01/12 (ter)**. O vídeo deve ser entregue **2 dias antes da arguição**, ou seja, até 29/11. Meta do grupo: **tudo pronto até 26/11 (qui)**, deixando sexta a domingo como folga para ajustes.

| Data | Meta | Quem |
|---|---|---|
| 12–14/11 | Estrutura do repositório, rascunho da gramática | MA ✅ |
| 17/11 (ter) | Divisão de tarefas · tabela de símbolos | DA ✅ |
| 20/11 (sex) | Lexer e testes · exemplos `.ml` · seção léxica do relatório | MA ✅ |
| 23/11 (seg) | `ast_nodes.py` (**urgente: destrava o interpretador**) · fechar as decisões em aberto · revisões dos itens a e b | AL · Todos · DA, AL |
| 24/11 (ter) | Parser e testes · interpretador sobre a AST | AL · DA |
| 25/11 (qua) | Integração, testes de laço, catálogo de erros · revisões cruzadas · seções do relatório | Todos |
| 26/11 (qui) | **Tudo pronto:** relatório em PDF, README, declaração de IA e **gravação do vídeo** | Todos |
| 27–28/11 (sex–sáb) | Folga para ajustes e correções | Todos |
| 29/11 (dom) | **Gravação e entrega do vídeo até 12h** (2 dias antes da arguição) | Todos |
| 30/11 (seg) | Ensaio da arguição e revisão final | Todos |
| 01/12 (ter) | **Apresentação** | Todos |

---

## Registro de contribuições

Preencher ao concluir cada tarefa. É a evidência de quem fez o quê.

| Data | Integrante | O que foi feito | Commit | Uso de IA (ferramenta e para quê) | Revisado por |
|---|---|---|---|---|---|
| 12/11/2026 | MA | Estrutura inicial do repositório e README | `4a54bb8`, `567b499` | — | |
| 14/11/2026 | MA | Rascunho de tokens, EBNF, tabela de transições e exemplos | `0203694` | Claude Sonnet 5.5 — rascunho inicial | |
| 14/11/2026 | MA | Primeira entrada do diário de bordo | `fd6ed77` | — | |
| 17/11/2026 | DA | Divisão de tarefas (`docs/Tasks.md`) | `088174d` | Claude — apoio na organização da divisão de tarefas | |
| 17/11/2026 | DA | Tabela de símbolos, `ErroSemantico` e testes iniciais do interpretador | `68c22e0` | Claude (Claude Code) — apoio no código e nos testes | |
| 20/11/2026 | MA | Lexer, testes do lexer, exemplos `.ml` e seção léxica do relatório | `c48e250`, `a3615ec` | Claude Sonnet 5.5 e ChatGPT — código, testes e texto | DA, AL |
| 22/11/2026 | DA | Revisão dos itens a e b, cronograma, diário e declaração de IA | `236dc0b`, `3ea46ed`, `c4c0689` | Claude Opus 5.5 (Claude Code) — revisão e redação | |
| 22/11/2026 | AL | Classes da AST e testes (PR #1); renomeia `relatorio.pdf` (PR #2); diário e posição sobre as decisões em aberto | `0ba5ceb`, `b419c69`, `eb2e406` | Claude Opus 5.5 (Claude Code) — código, testes e texto | DA |
| 23/11/2026 | MA | Correções da revisão: `requirements.txt`, BOM no lexer, gramática, declaração de IA, diário | `b37aad9`, `5207802`, `70b0273`, `4af8332`, `553dd0d` | Claude Sonnet 5.5 — correções de código e texto | AL |
| 24/11/2026 | DA | Merge dos PRs #1 e #2 e do branch de revisão (conflito no diário resolvido); revisão geral; BOM tratado em `tokenizar` + teste; saída esperada nos `.ml`; README; atualização deste arquivo | `dacbd73`, `ef6281a`, `5f20a59` | Claude Opus 5.5 (Claude Code) — revisão, correções e redação | |
| 24/11/2026 | DA | Interpretador sobre a AST (S1–S5, limite de iterações), `dividir()` e `formatar_valor()`, testes de laço e de laço infinito, mensagens no formato do lexer, seções do relatório (tabela de símbolos, semântica operacional, catálogo de erros, diagnóstico) e entrada no diário | `3742f56`, `3f80cd1` | Claude Opus 5.5 (Claude Code) — código, testes e redação | |
| 23–25/11/2026 | AL | Revisão dos itens a e b; integração do parser com o interpretador (`parse`), testes do parser e README (PR #5); diário (PRs #4 e #6) | `165eaa6`, `5534629`, `acc205f`, `2e4e2cd` | Claude Opus 5.5 (Claude Code) — código, testes, revisão e texto | |
| 26/11/2026 | DA | Merge dos PRs #4, #5 e #6; execução dos 17 exemplos do catálogo pelo compilador completo; mensagens sintáticas completadas (P2, P5) e `ParserError` no catálogo; testes de variável de controle não definida em `while` e `for` (incluindo um ponta a ponta); import direto de `ParserError` no interpretador; atualização deste arquivo e do diário | `99ab7b2`, `2d623ad`, `b5f7e75`, `531046a` | Claude Opus 5.5 (Claude Code) — conferência, testes e redação | Agente revisor (Claude Code) |
| 27/11/2026 | MA | Seção 2.1 do relatório em Markdown; uso de IA na declaração e no diário | `3a541fd`, `b29d2a0` | Claude Sonnet 5.5 — revisão e redação | DA |
| 28/11/2026 | AL | Seções 2.2 e 2.3 do relatório (análise sintática e AST) | `3f1dc12` | Claude Opus 5.5 (Claude Code) — apoio na redação; conferência e revisão minhas | DA |
| 28/11/2026 | DA | Merge do PR #7; revisão das seções 2.1, 2.2 e 2.3; correções: árvores concretas de while e for, diagrama da AST, Ex. 1 e rótulo do Ex. 4 na tabela de rejeição, contagens e linha do erro na seção léxica, declaração de IA do MA sem duplicação, formato da entrada do MA no diário, resultado esperado listado no topo dos testes inválidos do lexer e do parser, decisões da gramática marcadas como fechadas; atualização deste arquivo | `f5149f0`, `f0d349e` | Claude Opus 5.5 (Claude Code) — revisão, correções e redação | |
| 28/11/2026 | AL | Diário de 28/11, declaração de IA completa (etapas, finalidade, aceito/reescrito/descartado) e pendências do grupo no Tasks.md (PRs #8, #9 e #10) | `4edd8c4`, `97ae600`, `914898b` | Claude Opus 5.5 (Claude Code) — apoio na redação | DA (merge) |
| 28/11/2026 | DA | Rascunho da pergunta de pesquisa (4 exemplos de IA) e da fundamentação teórica | `506e51a` | Claude Opus 5.5 (Claude Code) — redação a partir do diário, dos commits e do código | MA (Exemplo 1) |
| 28/11/2026 | MA | Conferência do Exemplo 1 (BOM), roteiro e slides do vídeo, registro de IA na declaração e no diário | `ff026b5`, `d074e42` | Claude Sonnet 5.5 — roteiro, slides e estudo | |
| 29/11/2026 | DA | Versão final da pergunta de pesquisa e da fundamentação (sem marcas de rascunho); formatação e coerência da declaração de IA do MA; cronograma do vídeo; atualização deste arquivo e do diário | a commitar | Claude Opus 5.5 (Claude Code) — revisão e redação | |
| 29/11/2026 | AL | Montagem do relatório final em PDF (3 páginas) e conferência contra o código; gravação da minha parte do vídeo e edição das gravações num único vídeo; diário e declaração de IA | `02a7128`, a commitar | Claude Opus 5.5 (chat do Claude) — junção das seções; Claude Opus 5.5 (Claude Code) — conferência e apoio na redação | |
| | | | | | |

## Resumo por integrante

| Integrante | Itens como responsável | Itens como revisor | Commits |
|---|---|---|---|
| Alexandre (AL) | c, d, README, montagem do relatório, trecho de IA no vídeo | a, b, e, f | 12 |
| Davi (DA) | e, f, testes de laço, demo no vídeo | a, b, c, d | 12 (+10 merges) |
| Manuel (MA) | a, b, fundamentação teórica, arquitetura no vídeo | c, e, f, g | 15 |
