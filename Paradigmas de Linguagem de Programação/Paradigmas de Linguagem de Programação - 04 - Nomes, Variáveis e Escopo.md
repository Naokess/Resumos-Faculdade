# Paradigmas de Linguagem de Programação — 04 · Nomes, Variáveis e Escopo

> **Fonte:** Slides *Paradigmas de Linguagens de Programação — NOMES, VARIÁVEIS, ESCOPO* (Aula 04; extração em `/tmp/notas_faculdade/pdfs/Aula_04_-_Paradigmas_de_Linguagem_de_Programação_-_NOMES_VARIAVÉIS_ESCOPO.txt`), Prof. Maurício Aldenor Souza dos Santos — UNAMA.
> **Escopo:** Motivação da aula (sensores de drone e o artigo da BBC); a variável e seus seis atributos; 2.1 nomes — formato, convenções de nomenclatura, case sensitivity e palavras especiais (reservadas); 2.2 variável — nome, endereço/aliases, tipo e faixas, valor/r-value; 2.3 vinculação (binding) — estática × dinâmica, vinculação de tipos, vinculação de armazenamento e tempo de vida; exercício resolvido. A leitura complementar (artigo BBC) citada nesta aula é resumida na **Nota 05** desta disciplina.

---

## 1. Motivação da aula: sensores de um drone

Um **drone** possui vários sensores, entre eles:

- **Giroscópio** — mede a orientação: o eixo de rotação mantém a mesma direção;
- **Acelerômetro** — mede a aceleração própria do dispositivo;
- **Barômetro** — mede a pressão atmosférica.

**Pergunta da aula:** que **parâmetros/tipos** escolher para trabalhar com valores "os mais **precisos** possíveis"? E qual a **implicação de uma escolha equivocada**?

> Essa motivação remete ao artigo de leitura complementar — *"As falhas numéricas que podem causar desastres"* (BBC News Brasil, 14/05/2015; https://www.bbc.com/portuguese/noticias/2015/05/150513_vert_fut_bug_digital_ml) — sobre limites das faixas de valores numéricos (**estouro de inteiros**). Resumo fiel na **Nota 05**.

## 2. A variável e seus atributos

> *"A variável é uma **coleção de propriedades/atributos**. O **TIPO** é o mais importante. O projeto de tipos de dados exige considerar **escopo** e **tempo de vida**."*

Conceito central: **variável** = abstração de uma **célula de memória (ou coleção de células)** que guarda um valor.

### 2.1 Os seis atributos de uma variável

| # | Atributo | Papel |
|---|---|---|
| 1 | **Nome** | identificador usado pelo programador (2.2 da aula) |
| 2 | **Endereço** | posição de memória de máquina associada (2.2 da aula) |
| 3 | **Valor** | conteúdo da(s) célula(s) (2.2 da aula) |
| 4 | **Tipo** | faixa de valores + conjunto de operações (2.2 da aula) |
| 5 | **Tempo de vida** | período em que a variável está vinculada a uma posição de memória (2.3.1 da aula) |
| 6 | **Escopo** | onde a variável pode ser acessada (parte do capítulo de vinculações do Sebesta) |

## 3. 2.1 Nomes (identificadores)

**Nome** = cadeia de caracteres usada para identificar uma entidade no programa.

### 3.1 Formato de nomes — limites por linguagem

| Linguagem | Limite de caracteres |
|---|---|
| FORTRAN | até **6** caracteres |
| C | **63** caracteres internos / **31** caracteres externos |
| Java, C#, C++ | **sem limites** (na prática) |

### 3.2 Convenções de nomenclatura

| Convenção | Como é | Exemplos |
|---|---|---|
| **Snake Case** | palavras separadas por **sublinhado** (`_`) | `numero_01`, `total_soma`, `nota_aluno_av1` — muito usada nas décadas de **1970 e 1980**; **voltou com Python** |
| **camelCase** | várias palavras unidas; todas, exceto a **primeira**, começam com maiúscula | `totalSoma`, `notaAlunoAv1` — ⚠️ é um **estilo de programação**, não uma regra de projeto da linguagem |
| **Pascal Case** (Upper Camel Case) | igual camelCase, mas a **primeira letra também é maiúscula** | `TotalSoma`, `NotaAlunoAv1` |
| **Screaming Snake Case** | sublinhado + **todas maiúsculas** | `TOTAL_DE_PONTOS`, `VALOR_MAXIMO` |

### 3.3 Prefixos e marcadores específicos de linguagem

| Linguagem | Convenção |
|---|---|
| **PHP** | toda variável começa com **`$`** |
| **Perl** | **três tipos** de contêineres com marcadores: **hash `%`**, **array `@`**, **scalar `$`** |
| **Ruby** | **`@`** = variável de **instância**; **`@@`** = variável de **classe** |

### 3.4 Case sensitivity (sensibilidade a maiúsculas/minúsculas)

- **Java**: é sensível — `parserInt` **≠** `ParseInt` (nomes diferentes);
- **Pascal**: **não** há diferença entre maiúsculas e minúsculas.

### 3.5 2.1.2 Palavras especiais e palavras reservadas

- **Palavras especiais**: tornam os programas **mais legíveis** e **separam partes sintáticas** (ex.: `while`, `for`, `class`, `if`); a maioria é classificada como **palavra reservada**.
- **Palavra reservada** = palavra especial que **não pode ser redefinida** pelo programador como nome.
- ⚠️ Muitas palavras reservadas → **dificuldade de inventar nomes**. Exemplo: **COBOL tem mais de 300** — `count` (contador) já é reservado.

## 4. 2.2 Variável

**Motivação histórica:** na passagem da **linguagem de máquina** para a **linguagem de montagem (assembly)**, os endereços numéricos (absolutos) foram **substituídos por nomes** → programas mais legíveis, fáceis de escrever e manter.

### 4.1 a) Nome

Identificador escolhido pelo programador (seção 3).

### 4.2 b) Endereço

- Endereço de **memória de máquina** associado à variável; a associação varia conforme a linguagem.
- **Aliases (apelidos)**: quando **mais de um nome acessa a mesma posição de memória** → **problema de legibilidade**: trocar o valor de um **modifica o outro** sem o programador perceber.
  - Exemplo: variáveis `total` e `soma` apontando para a mesma célula.

### 4.3 c) Tipo

O **tipo** determina a **faixa de valores** e o **conjunto de operações**:

- **Exemplo — `int` em Java:** faixa de **−2.147.483.648** a **2.147.483.647**; operações: adição, subtração, multiplicação, divisão e módulo.

$$-2^{31} = -2.147.483.648 \quad \text{a} \quad 2^{31}-1 = 2.147.483.647$$

> ✅ **Conferido:** $2^{31}-1 = 2.147.483.647$ e $-2^{31} = -2.147.483.648$ (cálculo direto em Python). O limite superior 2.147.483.647 é o mesmo número que aparece no artigo da BBC (Nota 05) — registrador de 32 bits.

### 4.4 d) Valor

**Valor** = conteúdo da(s) célula(s) de memória.

- Exemplos da aula: `totalSoma = 134`; `notaAlunoAv1 = 7,5`.
- Quando o nome aparece no **lado direito** de uma atribuição, seu **r-value** é exigido (o valor armazenado).

## 5. 2.3 Vinculação (binding)

**Vinculação** = **associação entre um atributo e uma entidade** — por exemplo, uma variável e seu tipo, uma variável e seu valor, uma operação e seu símbolo. O **momento** em que a vinculação ocorre é o **tempo de vinculação**.

Exemplos da aula:

| Sentença | Vinculação |
|---|---|
| `contador : inteiro;` | variável → **tipo** |
| `contador = contador + 5;` | variável → **valor** |
| `pi = 3,14;` | variável → **valor** |

### 5.1 Vinculação estática × dinâmica

| Tipo | Ocorre | Exemplos |
|---|---|---|
| **Estática** | **uma única vez** e não muda durante a execução (comporta-se como **constante**) | `const` em **DART** (para melhor performance) |
| **Dinâmica** | muda em **tempo de execução** | **Python**, **JavaScript**, **DART** |

### 5.2 Vinculação de tipos (estática × dinâmica)

**Vinculação estática de tipos** — o tipo fica **fixo durante toda a vida útil** da variável.

- **Explícita:** uma sentença de declaração lista os nomes e especifica os tipos. Ex.: `contador : inteiro;`
- **Implícita:** por **convenções padronizadas**, sem sentenças de declaração. Ex.: **Visual Basic**; **DART** com `var`.

**Vinculação dinâmica de tipos** — o tipo **não é especificado por declaração nem determinado pelo nome**: é vinculado quando um **valor é atribuído** à variável. Ex.: **PHP, Python, JavaScript**; **DART** com `dynamic`; **Ruby**.

⚠️ **Duas desvantagens da dinâmica (OBS da aula):**

1. Programas **menos confiáveis** — a **detecção de erros pelo compilador é reduzida**;
2. Permite atribuir **valores de quaisquer tipos a quaisquer variáveis** — tipos incorretos em **lados direitos de atribuições não são detectados** como erros.

### 5.3 2.3.1 Vinculação de armazenamento e tempo de vida

| Termo | Definição |
|---|---|
| **ALOCAÇÃO** | obter uma célula de memória do **conjunto disponível** |
| **LIBERAÇÃO** | colocar uma célula desvinculada **de volta ao conjunto** |
| **TEMPO DE VIDA** | período durante o qual a variável está **vinculada a uma posição de memória específica** — começa quando ela é vinculada a uma célula e termina quando é desvinculada |

> **Escopo** (o 6º atributo) — onde a variável é acessível — e o estudo de **blocos** e de **escopo estático × dinâmico** compõem o restante do capítulo sobre vinculações no Sebesta; os slides desta aula concentram-se nos demais atributos acima.

## 6. Exercício 01 (atividade da aula) — resolvido

**Enunciado:** um sistema de **Algoritmo Genético** (IA) deve encontrar a **melhor rota de entrega entre cidades do Pará** (menor distância em km; valores **reais**). O sistema deve ser capaz de trabalhar com **qualquer tipo de dado numérico**, ou seja, exige **vinculação dinâmica de tipos**. Qual linguagem usar?

Alternativas: a) Python · b) C · c) C++ · d) Java · e) COBOL

**Resolução (aplicando a aula):**

| Linguagem | Vinculação de tipos | Adequada? |
|---|---|---|
| C | estática (explícita) | ❌ |
| C++ | estática (explícita) | ❌ |
| Java | estática (explícita) | ❌ |
| COBOL | estática (explícita) | ❌ |
| **Python** | **dinâmica** (tipo definido na atribuição) | ✅ |

> ✅ **Conferido:** das alternativas, **Python (a)** é a única com **vinculação dinâmica de tipos** — exigência do enunciado. Resposta: **letra (a)**.

## 7. Biblioteca e materiais de apoio

- SEBESTA, Robert W. *Conceitos de Linguagens de Programação.* 11. ed. Bookman, 2018 (ISBN 9788582604694).
- PERKOVIC, Ljubomir. *Introdução à Programação com Python.* LTC, 2016 (ISBN 9788521630937).
- TUCKER, Allen B.; NOONAN, Robert E. *Linguagens de Programação: Princípios e Paradigmas.* 2. ed. AMGH, 2014 (ISBN 9788563308566).
- Material de apoio sobre o funcionamento do computador (UFPE/CIn): https://www.cin.ufpe.br/~if674cc/aulas/AulaInfraHW-FuncionamentoComputador.pdf
- Leitura complementar: **Nota 05** desta disciplina (resumo do artigo BBC "As falhas numéricas que podem causar desastres").