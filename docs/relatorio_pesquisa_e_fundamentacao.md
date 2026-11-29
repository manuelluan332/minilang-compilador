# Pergunta de pesquisa e fundamentação teórica — RASCUNHO

> **Rascunho para o grupo revisar** (redigido por Davi com o Claude Opus 5.5 via Claude Code, em
> 28/11, a partir do diário de bordo, dos commits e do código). Cada exemplo de IA tem um
> responsável, que deve conferir o texto, corrigir o que não aconteceu como descrito e completar
> com as próprias palavras. Os trechos marcados com **[conferir: X]** dependem dessa confirmação.
> Depois da revisão, este texto entra no `relatorio.pdf` e esta nota sai.

---

## 1. Pergunta de pesquisa

> *Em que etapas da construção de um compilador a IA generativa foi mais útil e onde ela
> introduziu erros que exigiram correção humana?*

**Resposta do grupo.** A IA (Claude Sonnet 5.5, Claude Opus 5.5 via Claude Code e ChatGPT GPT-6)
foi mais útil nas etapas em que o resultado é a tradução quase direta de uma especificação formal
já fixada pelo grupo: o lexer a partir da tabela de transições, as classes da AST a partir da EBNF,
o parser descendente recursivo (um método por produção) e a geração em massa de testes. Também
ajudou no estudo dos conceitos (AFN, AFD, construção dos subconjuntos) e na redação. Os erros
apareceram onde a resposta certa dependia de um contexto que **não estava no pedido**: a
especificação completa do enunciado, detalhes da linguagem hospedeira (Python), o ambiente de
execução (Windows) e a coerência entre arquivos que mudavam ao longo do projeto. Em todos os casos,
o erro só foi encontrado por um humano comparando o resultado com o enunciado ou executando o
código, nunca pela própria IA. Os quatro exemplos abaixo mostram esse padrão.

### Exemplo 1 — Falha: o BOM do Windows virava erro léxico (lexer) [conferir: Manuel]

O lexer gerado pelo Claude abria o arquivo com `encoding="utf-8"`. Em arquivos `.ml` salvos por
editores do Windows, o texto começa com o caractere invisível U+FEFF (BOM), que essa codificação
mantém. O lexer o lia como primeiro caractere do programa e lançava *caractere inválido* na linha
1, coluna 1, em um programa correto. O erro foi apontado na revisão do Alexandre (23/11) e corrigido
pelo Manuel (`5207802`), e depois também dentro de `tokenizar()` (`3742f56`), para valer em
qualquer entrada:

```python
# antes                                   # depois
open(arq, encoding="utf-8")               open(arq, encoding="utf-8-sig")
self.codigo = codigo                      self.codigo = codigo.removeprefix("﻿")
```

**Conceito envolvido:** o lexer reconhece cadeias sobre o alfabeto Σ da linguagem; U+FEFF não
pertence a Σ, então o AFD vai corretamente de `q0` para `q_err`. O lexer estava certo em relação
ao autômato; o erro era de **entrada**: o BOM é metadado de codificação, e não parte do programa,
e por isso deve ser removido antes da análise léxica.

### Exemplo 2 — Falha: campos do `For` fora da especificação (AST) [conferir: Alexandre]

A primeira versão de `src/ast_nodes.py` gerada pelo Claude Opus 5.5 nomeava os campos do nó `For`
como `inicio` e `passo`. O código funcionava, mas o item (d) do enunciado pede explicitamente os
campos *inicialização, condição, atualização e corpo*. Ao comparar o código com o enunciado, os
nomes foram trocados para `inicializacao`, `condicao`, `atualizacao` e `corpo` (`0ba5ceb`).

**Conceito envolvido:** a AST é a interface entre o parser e o interpretador; cada campo deve
corresponder a uma parte da produção `para = "for" "(" atribuicao ";" expressao ";" atribuicao ")"
bloco` com papel semântico próprio. A IA seguiu apenas a gramática do repositório e não a
especificação completa, que estava fora do contexto que recebeu.

### Exemplo 3 — Acerto: `1 == true` em Python (interpretador) [conferir: Davi]

Ao gerar a verificação de tipos, a IA apontou que, em Python, `bool` é subclasse de `int`:
`isinstance(True, int)` é verdadeiro e `1 == True` também. Uma verificação ingênua com
`isinstance(v, int)` deixaria passar `1 + true` como soma de inteiros e avaliaria `1 == true` como
verdadeiro, violando as restrições S2 e S5 da MiniLang. A solução aceita testa o tipo exato, com
`bool` antes de `int`:

```python
def tipo_de(valor):
    if type(valor) is bool:
        return TIPO_BOOL
    if type(valor) is int:
        return TIPO_INT
```

O caso é coberto por `test_igualdade_entre_tipos_diferentes` e `test_soma_de_inteiro_com_booleano`.

**Conceito envolvido:** a semântica da linguagem-objeto (MiniLang, com `int` e `bool` disjuntos)
não pode herdar a semântica da linguagem de implementação (Python). O sistema de tipos é parte da
definição da linguagem, e o interpretador deve impô-lo explicitamente.

### Exemplo 4 — Falha: lacuna nos testes gerados (interpretador) [conferir: Davi]

Os testes do interpretador gerados em 24/11 cobriam condição não booleana em `if`, `while` e `for`
e variável não definida em expressões comuns, mas **não** o caso que o item (e) pede
explicitamente: *variável de controle não definida* em laço. A suíte passava inteira, e a lacuna
só apareceu em 26/11, quando cada entrega do item (e) foi comparada com os testes existentes. Foram
acrescentados três testes (`531046a`), entre eles o primeiro teste ponta a ponta da suíte
(código-fonte → lexer → parser → interpretador):

```python
codigo = "for (i = 0; j < 10; i = i + 1) { print(i); }"
# Erro semântico na linha 1, coluna 13: variável 'j' não definida
```

Na mesma revisão, o agente revisor do Claude Code notou que outro teste novo *dizia* verificar que
a inicialização do `for` executa, mas não verificava; o teste foi corrigido para conferir `i == 0`
na tabela de símbolos.

**Conceito envolvido:** testes mostram a presença de erros, não a ausência. Uma suíte que passa só
prova os casos que contém; a cobertura das exigências tem de ser conferida contra a especificação,
e no `for` a ordem da semântica operacional (inicialização, depois condição) determina em que
momento o erro aparece.

### Síntese

| Etapa | Utilidade da IA | Erros que exigiram correção humana |
|---|---|---|
| Definição formal (EBNF, tokens) | Alta: rascunho completo da gramática e das tabelas | Decisões de projeto (`/* */`, comparação não associativa, sem menos unário) tiveram de ser tomadas pelo grupo |
| Lexer | Alta: código direto da tabela de transições | BOM (Ex. 1) |
| Parser e AST | Alta: um método por produção, sem retrocesso | Nomes dos campos do `For` (Ex. 2); teste preso à linha 3 do `programa_invalido.ml`, que quebrou quando o arquivo ganhou comentários |
| Interpretador | Alta, com acertos não triviais (Ex. 3) | Nenhum erro de lógica encontrado; lacuna de testes (Ex. 4) |
| Testes | Alta em volume | Cobertura incompleta em relação ao enunciado (Ex. 4) |
| Relatório | Média: organização e redação | Contagens desatualizadas (34 → 125 testes) e números de linha errados, corrigidos na revisão cruzada |

A conclusão do grupo é que a IA acelera muito a passagem da especificação para o código, mas não
substitui a verificação: as revisões cruzadas, a execução dos exemplos e a comparação com o
enunciado encontraram todos os erros acima.

---

## 2. Fundamentação teórica

Esta seção liga cada decisão do projeto ao conteúdo da disciplina, indicando como o conceito foi
aplicado ou por que foi descartado.

**Hierarquia de Chomsky e divisão em fases.** A MiniLang foi separada em três níveis da
hierarquia, um por fase. Os tokens (`NUM`, `ID`, operadores) formam uma **linguagem regular** e
são reconhecidos por um autômato finito (lexer). A estrutura dos comandos e das expressões, com
parênteses e blocos aninhados, exige uma **gramática livre de contexto**, porque o balanceamento
de `(` e `)` não é regular (lema do bombeamento). As restrições S1 a S5 (variável definida antes
do uso, tipos compatíveis, condição booleana) dependem do contexto e dos valores e não podem ser
expressas na EBNF; por isso ficam no interpretador. Essa divisão explica por que `1x` é erro
léxico, `for (i = 0; i < 10)` é erro sintático e `while (1 + 2)` é erro semântico.

**Expressões regulares e autômatos (aplicado).** Cada token foi definido por uma expressão regular
(`NUM = [0-9]+`, `ID = [a-zA-Z_][a-zA-Z0-9_]*`). Pelo teorema de Kleene, cada uma tem um autômato
finito equivalente: a construção de Thompson gera um AFN com transições ε, a construção dos
subconjuntos gera um AFD e a minimização reúne estados equivalentes (seção 2.1). O lexer
implementa diretamente esse AFD, com **maior casamento** (`<=` é um token, e não `<` seguido de `=`)
e consulta a uma tabela de palavras reservadas, para que `while` seja `WHILE` e `whiles` seja `ID`.
**Descartado:** gerador de lexer (flex). A tabela é pequena o bastante para ser escrita e
justificada à mão, o que deixa a ligação entre o AFD e o código visível.

**Gramáticas LL(1) e análise descendente (aplicado).** A EBNF foi escrita sem recursão à esquerda
(repetição `{ ... }` no lugar de `soma = soma "+" termo`) e com alternativas de conjuntos FIRST
disjuntos, o que a torna LL(1) e permite um parser **descendente recursivo preditivo** com um token
de lookahead e sem retrocesso. A **precedência** vem dos níveis da gramática (`comparacao` → `soma`
→ `termo` → `fator`), e a **associatividade à esquerda** vem do laço que acumula o resultado como
filho esquerdo. O corpo de `if`, `while` e `for` é sempre um bloco, o que elimina o *dangling else*.
**Descartados:** LL(1) com tabela, que reconhece a mesma classe de gramáticas mas afasta o código da
gramática; e LR (SLR/LALR), que aceita mais gramáticas mas exige um gerador e dá mensagens de erro
menos diretas (seção 2.2).

**Árvore sintática concreta × AST (aplicado).** A árvore concreta registra cada não terminal e
cada token da derivação; a AST guarda só o que a execução usa. Os níveis de precedência sem
operador, os parênteses e os delimitadores são eliminados, porque o agrupamento já fica na forma da
árvore (seção 2.3). No `for`, as três cláusulas viram campos separados do nó, na ordem em que a
semântica operacional as executa.

**Tabela de símbolos e semântica operacional (aplicado).** A tabela de símbolos é um dicionário
nome → (tipo, valor) com **escopo único**, suficiente porque o enunciado deixa funções e escopo
aninhado fora do escopo. A semântica de cada comando foi descrita em **semântica natural
(big-step)**, `⟨c, σ⟩ ⇓ σ'`, e o `for` foi definido como açúcar sintático de `while`. A
verificação de tipos é **dinâmica**, feita durante a execução. **Descartada:** a verificação
estática de tipos, que exigiria uma fase separada de análise semântica antes da execução e não é
pedida para uma linguagem sem declarações.

**Problema da parada (aplicado).** Não existe algoritmo que decida, para todo programa, se um laço
termina. Por isso o interpretador não tenta detectar laços infinitos; ele impõe um **limite de
iterações** por laço (100 000), configurável, o que garante que a suíte de testes não trava.

**Tratamento de erros (aplicado e descartado).** Cada fase para no primeiro erro e informa a fase,
a linha, a coluna, o esperado e o encontrado. **Descartada:** a recuperação em modo pânico, que
descarta tokens até um sincronizador (`;` ou `}`) para continuar a análise. Em programas curtos,
ela gera erros em cascata que confundem mais do que ajudam, e um erro semântico em tempo de
execução impede que o interpretador continue (seção de catálogo de erros).

**Interpretação × compilação (aplicado e descartado).** O projeto implementa o *front-end* clássico
(léxico, sintático, AST) e executa a AST diretamente. **Descartadas:** a geração de código
intermediário, a otimização e a geração de código nativo, que o enunciado deixa fora do escopo e que
não acrescentariam nada à execução de programas deste tamanho.
