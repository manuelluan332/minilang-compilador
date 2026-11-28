# 2.2 Análise sintática

O parser da MiniLang (`src/parser.py`) recebe a lista de tokens produzida pelo lexer e constrói a
árvore sintática abstrata (AST) do programa. Quando a sequência de tokens não pertence à linguagem
gerada pela gramática, ele lança `ParserError` com a linha e a coluna do token inesperado.

## Técnica adotada: descendente recursivo preditivo

Cada produção da EBNF de `docs/gramatica.md` (seção 3) virou um método do parser: `programa()`,
`comando()`, `atribuicao()`, `impressao()`, `condicional()`, `enquanto()`, `para()`, `bloco()`,
`expressao()`, `comparacao()`, `soma()`, `termo()` e `fator()`. Uma repetição `{ ... }` da EBNF vira
um laço `while` no código, e um opcional `[ ... ]` vira um `if`. O parser decide o que fazer olhando
apenas o token atual (um token de lookahead), sem retrocesso.

**Por que a técnica é compatível com a gramática.** Um parser descendente preditivo com um token de
lookahead exige uma gramática LL(1). A gramática da MiniLang atende às condições:

1. **Não há recursão à esquerda.** As listas de operandos usam repetição (`soma = termo { ("+" | "-") termo }`)
   em vez de regras como `soma = soma "+" termo`, que levariam o método `soma()` a chamar a si mesmo
   sem consumir nenhum token.
2. **As alternativas começam por tokens diferentes.** Em `comando`, os conjuntos FIRST são disjuntos:
   `ID` (atribuição), `print`, `if`, `while`, `for` e `{` (bloco). Em `fator`, também: `NUM`, `true`,
   `false`, `ID` e `(`.
3. **Os opcionais e as repetições não se confundem com o que vem depois.** O `else` só pode aparecer
   logo após o bloco do `if`, e nenhum comando começa com `else`. Os operadores `+ -` não pertencem
   ao FOLLOW de `soma`, os operadores `* /` não pertencem ao FOLLOW de `termo`, e os operadores de
   comparação não pertencem ao FOLLOW de `comparacao`, que é `{ ")", ";" }`.
4. **Não há *dangling else*.** O corpo de `if`, `else`, `while` e `for` é sempre um bloco `{ ... }`,
   então cada `else` pertence sem ambiguidade ao `if` cujo bloco acabou de fechar.

## Precedência e associatividade

A precedência vem da estrutura em níveis da gramática: `comparacao` chama `soma`, que chama `termo`,
que chama `fator`. Quanto mais fundo o nível, mais forte o operador liga. Em `soma()`, cada operando é
produzido por uma chamada completa a `termo()`, que consome **todos** os `*` e `/` seguidos antes de
devolver o controle. Por isso, um `+` nunca separa os operandos de um `*`.

A associatividade à esquerda vem do laço em `soma()` e `termo()` (trecho de `soma()`):

```python
esq = self.termo()
while self._atual().tipo in OPS_SOMA:
    op = self._avancar()
    dir_ = self.termo()
    esq = BinOp(op.lexema, esq, dir_, linha=op.linha, coluna=op.coluna)
```

A cada volta, o resultado acumulado até ali vira o filho esquerdo do novo nó. Assim, `a - b - c` vira
`(a - b) - c`. A comparação é **não associativa**: `comparacao()` usa `if` em vez de `while` e aceita no
máximo um operador. Em `a < b < c`, depois de `a < b` a expressão termina, e o parser acusa
`esperado ';', encontrado '<'`.

## Árvores sintáticas de `1 + 2 * 3` e `(1 + 2) * 3`

Árvore sintática concreta (cada nó é um não terminal da EBNF):

```
1 + 2 * 3                               (1 + 2) * 3

expressao                               expressao
└─ comparacao                           └─ comparacao
   └─ soma                                 └─ soma
      ├─ termo                                └─ termo
      │  └─ fator: NUM 1                         ├─ fator
      ├─ "+"                                     │  ├─ "("
      └─ termo                                   │  ├─ expressao
         ├─ fator: NUM 2                         │  │  └─ comparacao
         ├─ "*"                                  │  │     └─ soma
         └─ fator: NUM 3                         │  │        ├─ termo
                                                 │  │        │  └─ fator: NUM 1
                                                 │  │        ├─ "+"
                                                 │  │        └─ termo
                                                 │  │           └─ fator: NUM 2
                                                 │  └─ ")"
                                                 ├─ "*"
                                                 └─ fator: NUM 3
```

AST gerada pelo parser (`python -m src.parser`, função `formatar`):

```
1 + 2 * 3              (1 + 2) * 3
BinOp +                BinOp *
  Num 1                  BinOp +
  BinOp *                  Num 1
    Num 2                  Num 2
    Num 3                Num 3
```

**Por que são diferentes.** Em `1 + 2 * 3`, a multiplicação está dentro de um `termo`, que é operando
do `+`; por isso o `*` fica embaixo e é calculado primeiro (resultado 7). Em `(1 + 2) * 3`, os
parênteses levam a soma para dentro de um `fator` (`"(" expressao ")"`), que passa a ser operando do
`*`; agora é o `+` que fica embaixo (resultado 9). A posição de cada operador na árvore define a ordem
de avaliação.

## Árvores sintáticas de `while` e `for`

Árvore sintática concreta de `while (x > 0) { x = x - 1; }`, seguindo a produção
`enquanto = "while" "(" expressao ")" bloco` (cadeias de um só filho abreviadas com `─`):

```
enquanto
├─ "while"
├─ "("
├─ expressao                                   ← condição
│  └─ comparacao
│     ├─ soma ─ termo ─ fator: ID x
│     ├─ op_comp: ">"
│     └─ soma ─ termo ─ fator: NUM 0
├─ ")"
└─ bloco                                       ← corpo
   ├─ "{"
   ├─ comando
   │  ├─ atribuicao
   │  │  ├─ ID x
   │  │  ├─ "="
   │  │  └─ expressao ─ comparacao ─ soma
   │  │                              ├─ termo ─ fator: ID x
   │  │                              ├─ "-"
   │  │                              └─ termo ─ fator: NUM 1
   │  └─ ";"
   └─ "}"
```

Árvore sintática concreta de `for (i = 0; i < 3; i = i + 1) { print(i); }`, seguindo a produção
`para = "for" "(" atribuicao ";" expressao ";" atribuicao ")" bloco`, com as três cláusulas
destacadas:

```
para
├─ "for"
├─ "("
├─ atribuicao                                  ◄══ 1. INICIALIZAÇÃO
│  ├─ ID i
│  ├─ "="
│  └─ expressao ─ comparacao ─ soma ─ termo ─ fator: NUM 0
├─ ";"
├─ expressao                                   ◄══ 2. CONDIÇÃO
│  └─ comparacao
│     ├─ soma ─ termo ─ fator: ID i
│     ├─ op_comp: "<"
│     └─ soma ─ termo ─ fator: NUM 3
├─ ";"
├─ atribuicao                                  ◄══ 3. ATUALIZAÇÃO
│  ├─ ID i
│  ├─ "="
│  └─ expressao ─ comparacao ─ soma
│                                 ├─ termo ─ fator: ID i
│                                 ├─ "+"
│                                 └─ termo ─ fator: NUM 1
├─ ")"
└─ bloco                                       ← corpo
   ├─ "{"
   ├─ comando
   │  ├─ impressao
   │  │  ├─ "print"
   │  │  ├─ "("
   │  │  ├─ expressao ─ comparacao ─ soma ─ termo ─ fator: ID i
   │  │  └─ ")"
   │  └─ ";"
   └─ "}"
```

As mesmas árvores na forma abstrata gerada pelo parser. Nelas, os tokens `while`, `for`, `(`, `)`,
`;`, `{` e `}` da árvore concreta não aparecem, porque o tipo do nó já identifica o comando (seção 2.3).

```
while (x > 0) { x = x - 1; }            for (i = 0; i < 3; i = i + 1) { print(i); }

While                                   For
  BinOp >          ← condição             Atribuicao i      ← 1. inicialização
    Var x                                   Num 0
    Num 0                                 BinOp <           ← 2. condição
  Bloco            ← corpo                  Var i
    Atribuicao x                            Num 3
      BinOp -                             Atribuicao i      ← 3. atualização
        Var x                               BinOp +
        Num 1                                 Var i
                                              Num 1
                                          Bloco             ← corpo
                                            Print
                                              Var i
```

**Como as produções de `while` e `for` são tratadas.** `enquanto()` consome, em sequência, `while`,
`(`, uma `expressao`, `)` e um `bloco`. `para()` consome `for`, `(`, uma `atribuicao`, `;`, uma
`expressao`, `;`, outra `atribuicao`, `)` e um `bloco`. Como nenhuma das três cláusulas do `for` é
opcional na gramática, também não há `if` no código que permita pulá-las: se faltar uma cláusula, o
próximo `_consumir` encontra um token diferente do esperado e lança `ParserError`.

## Rejeição das entradas inválidas do item (a)

| Exemplo do item (a) | Resultado |
|---|---|
| Ex. 1: programa com `while`, `for` e `if`/`else` (válido) | Aceito: o parser constrói a AST sem erro (`test_exemplo_1_da_gramatica`) |
| Ex. 2: `valor = 1x + 2;` (léxico) | Rejeitado antes do parser, pelo lexer: `Erro léxico … número seguido de letra: '1x'` |
| Ex. 3: `for (i = 0; i < 10) { print(i); }` (laço mal formado) | `Erro sintático na linha 1, coluna 19: esperado ';', encontrado ')'`: depois de `i < 10`, `para()` espera o `;` da cláusula de atualização |
| Ex. 4: `x = (1 + ;` (sintático) | `Erro sintático na linha 1, coluna 10: esperado número, 'true', 'false', identificador ou '(', encontrado ';'`: `;` não pertence a FIRST(`fator`) |
| Ex. 5: `while (1 + 2) { print(1); }` (semântico) | Aceito pelo parser, porque é sintaticamente correto; rejeitado pelo interpretador (S4, condição não booleana) |

O mesmo erro do Ex. 3 aparece no `exemplos/programa_invalido.ml` (linha 7, coluna 19). Os testes do
parser são 20 válidos (`tests/validos/test_parser_valido.py`) e 15 inválidos
(`tests/invalidos/test_parser_invalido.py`), entre eles o laço mal formado, a comparação encadeada, o
menos unário e o bloco não fechado.

## Comparação com outras técnicas

**LL(1) com tabela.** Reconhece a mesma classe de gramáticas que o descendente recursivo preditivo,
mas troca as chamadas de método por uma pilha explícita e uma tabela `M[não terminal, token]`
construída a partir dos conjuntos FIRST e FOLLOW. A vantagem é que a tabela pode ser gerada e
verificada automaticamente, e conflitos aparecem como células com duas entradas. A desvantagem, para
este projeto, é que a tabela precisaria ser construída e mantida à mão, e a montagem da AST passaria a
depender de ações associadas às produções, longe da estrutura da gramática.

**LR (SLR, LALR, como no yacc/bison).** Análise ascendente, que reconhece uma classe maior de
gramáticas, inclusive com recursão à esquerda, e por isso dispensaria a reescrita com repetições. Em
compensação, a tabela de estados é grande demais para ser feita à mão e exige um gerador; conflitos
*shift/reduce* e *reduce/reduce* são mais difíceis de entender; e as mensagens de erro costumam ser
menos diretas.

**Por que o grupo ficou com o descendente recursivo.** A gramática já é LL(1), então o poder extra do
LR não traria vantagem. No descendente recursivo, cada método corresponde a uma produção da EBNF, o
que deixa a ligação entre gramática e código visível e fácil de defender, e as mensagens de erro saem
diretamente do ponto em que o token esperado não apareceu (`esperado X, encontrado Y`).

---

# 2.3 Árvore sintática abstrata (AST)

## Definição dos nós

Os nós estão em `src/ast_nodes.py`, como `dataclasses`. Todos herdam de `No`, que guarda `linha` e
`coluna` do token de origem, usadas nas mensagens de erro do interpretador.

| Nó | Campos | Produção da EBNF |
|---|---|---|
| `Programa` | `comandos` (lista) | `programa` |
| `Bloco` | `comandos` (lista) | `bloco` |
| `Atribuicao` | `nome`, `expressao` | `atribuicao` |
| `Print` | `expressao` | `impressao` |
| `If` | `condicao`, `entao` (Bloco), `senao` (Bloco ou nulo) | `condicional` |
| `While` | `condicao`, `corpo` (Bloco) | `enquanto` |
| `For` | `inicializacao` (Atribuicao), `condicao`, `atualizacao` (Atribuicao), `corpo` (Bloco) | `para` |
| `BinOp` | `op`, `esq`, `dir` | `comparacao`, `soma`, `termo` (quando há operador) |
| `Num` | `valor` (inteiro) | `NUM` |
| `Bool` | `valor` (booleano) | `true` / `false` |
| `Var` | `nome` | `ID` em expressão |

## AST de um programa completo com laço

```
soma = 0;
for (i = 0; i < 3; i = i + 1) { soma = soma + i; }
print(soma);
```

Diagrama da AST (cada caixa é um nó; o rótulo na aresta é o nome do campo em `src/ast_nodes.py`):

```
                              ┌──────────┐
                              │ Programa │
                              └────┬─────┘
                                   │ comandos
           ┌───────────────────────┼──────────────────────────────┐
           ▼                       ▼                              ▼
  ┌─────────────────┐          ┌───────┐                      ┌───────┐
  │ Atribuicao soma │          │  For  │                      │ Print │
  └────────┬────────┘          └───┬───┘                      └───┬───┘
           │ expressao             │                              │ expressao
           ▼                       │                              ▼
       ┌───────┐                   │                        ┌──────────┐
       │ Num 0 │                   │                        │ Var soma │
       └───────┘                   │                        └──────────┘
        ┌──────────────────┬───────┴──────────┬───────────────────┐
        │ inicializacao    │ condicao         │ atualizacao       │ corpo
        ▼                  ▼                  ▼                   ▼
 ┌──────────────┐     ┌─────────┐      ┌──────────────┐      ┌───────┐
 │ Atribuicao i │     │ BinOp < │      │ Atribuicao i │      │ Bloco │
 └──────┬───────┘     └────┬────┘      └──────┬───────┘      └───┬───┘
        │ expressao   esq  │  dir             │ expressao        │ comandos
        ▼              ┌───┴───┐              ▼                  ▼
    ┌───────┐          ▼       ▼         ┌─────────┐    ┌─────────────────┐
    │ Num 0 │      ┌───────┐┌───────┐    │ BinOp + │    │ Atribuicao soma │
    └───────┘      │ Var i ││ Num 3 │    └────┬────┘    └────────┬────────┘
                   └───────┘└───────┘    esq  │  dir             │ expressao
                                          ┌───┴───┐              ▼
                                          ▼       ▼         ┌─────────┐
                                      ┌───────┐┌───────┐    │ BinOp + │
                                      │ Var i ││ Num 1 │    └────┬────┘
                                      └───────┘└───────┘    esq  │  dir
                                                             ┌───┴────┐
                                                             ▼        ▼
                                                      ┌──────────┐┌───────┐
                                                      │ Var soma ││ Var i │
                                                      └──────────┘└───────┘
```

A mesma árvore em texto indentado, como sai de `python -m src.parser` (função `formatar`):

```
Programa
  Atribuicao soma
    Num 0
  For
    Atribuicao i          ← inicialização
      Num 0
    BinOp <               ← condição
      Var i
      Num 3
    Atribuicao i          ← atualização
      BinOp +
        Var i
        Num 1
    Bloco                 ← corpo
      Atribuicao soma
        BinOp +
          Var soma
          Var i
  Print
    Var soma
```

## Justificativa: a AST preserva a semântica da gramática

A árvore sintática concreta tem um nó para cada não terminal e cada token usados na derivação. A AST
guarda só o que o interpretador precisa para executar o programa. O que ela elimina:

- **a cadeia de níveis** `expressao → comparacao → soma → termo → fator`: quando um nível não tem
  operador, ele só repassa o filho, sem acrescentar significado. Na AST, um `BinOp` só existe onde há
  de fato um operador;
- **os parênteses**: eles só servem para agrupar, e o agrupamento já fica registrado na forma da
  árvore. `1 + 2 * 3` e `(1 + 2) * 3` geram ASTs diferentes mesmo sem nó de parêntese;
- **os separadores e delimitadores** (`;`, `{`, `}`, `(`, `)` dos comandos) e as **palavras
  reservadas**: o tipo do nó (`While`, `For`, `If`, `Print`) já identifica o comando;
- **a forma das repetições** `{ ... }` da EBNF, que vira uma lista (`comandos`).

O que a AST mantém é exatamente o que a semântica operacional usa: o operador e a ordem dos operandos
(`esq`, `dir`), o valor e o tipo dos literais (`Num` × `Bool`, necessários para as restrições S2, S4 e
S5), o nome das variáveis (S1), a ordem dos comandos e, no `for`, as quatro partes em campos
separados, que o interpretador executa na ordem inicialização, condição, corpo e atualização. Tudo o
que pode mudar o resultado da execução fica representado em algum campo da AST, como mostram as
árvores diferentes de `1 + 2 * 3` e `(1 + 2) * 3`. Portanto, a simplificação não perde informação
necessária à execução: o interpretador (`src/interpreter.py`) executa os programas apenas a partir da
AST, sem consultar os tokens nem o texto original.

Os testes da AST (`tests/validos/test_ast.py`, 6 testes) montam à mão as árvores de `1 + 2 * 3` e de
um `for` com as três cláusulas e conferem a estrutura. Os testes do parser conferem que ele produz
essas mesmas árvores a partir do código-fonte.

## Uso de IA e verificação humana

O parser, a AST e os testes foram gerados com o Claude Opus 5.5 (via Claude Code) e revisados antes
de cada commit. Dois erros da IA exigiram correção:

1. **Nomes dos campos do `For`.** A primeira versão usava `inicio` e `passo`. Ao comparar o código
   com o enunciado, que pede os campos inicialização, condição, atualização e corpo (item d), os nomes
   foram trocados para `inicializacao` e `atualizacao`. A IA tinha seguido só a gramática do
   repositório, sem a especificação completa.
2. **Teste preso à posição do erro.** O teste do `programa_invalido.ml` fixava o erro na linha 3 e
   quebrou quando o arquivo de exemplo ganhou comentários no topo; foi corrigido para a linha 7. O
   conceito envolvido é que o lexer calcula a linha e a coluna de cada token sobre o texto inteiro,
   comentários incluídos.

Um acerto conferido: a estrutura em níveis gerada para as expressões respeitou a precedência e a
associatividade da tabela da gramática, o que foi confirmado pelos testes de `1 + 2 * 3`,
`(1 + 2) * 3`, `a - b - c` e `8 / 4 / 2`.
