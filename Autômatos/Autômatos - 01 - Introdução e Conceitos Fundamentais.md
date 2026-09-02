# Autômatos — 01 · Introdução e Conceitos Fundamentais

> Fonte: `Aula_1_-_Introdução_e_Conceitos_Fundamentais.txt` (deck "Conceitos Fundamentais", Prof. Dr. Diego Abreu, Belém, xx de Agosto de 2025) e bloco de abertura do deck "Conceitos Básicos de Linguagens (Unidade I)" — slides 2–56, rotulados "Aula 1" no cabeçalho, porém contidos no arquivo `Aula_2_-_Linguagens_Formais_e_Gramática.txt`
> Escopo: panorama da disciplina (ciência × engenharia × tecnologia, ciência da computação), motivação (autômatos, regex, compiladores, computabilidade) e conceitos fundamentais de linguagens formais: símbolo, alfabeto, cadeia (palavra), concatenação, fecho de Kleene, linguagem, sentença — com exemplos e quizzes. A continuação do mesmo deck (slides 57–106: gramáticas, reconhecedores, Hierarquia de Chomsky) está na nota "Autômatos — 02"

---

## Visão geral do deck

| Bloco | Assunto | Slides |
| ----- | ------- | ------ |
| A | Panorama geral: o que é ciência, ciência da computação, linguagens de programação | abertura |
| B | Motivação da disciplina: complexidade, teoria dos autômatos, regex, compiladores, computabilidade | meio |
| C | Símbolo, cadeia e alfabeto; convenções | 13–18 (aprox.) |
| D | Tamanho da palavra; comprimento e cadeia vazia; concatenação; prefixos, sufixos, subcadeias; reverso e repetição | 19–27 (aprox.) |
| E | Alfabeto, sentença e linguagem; linguagem formal | 28–35 (aprox.) |
| F | Concatenação de linguagens; fechamento reflexivo e transitivo (fecho de Kleene) | 36–41 (aprox.) |
| G | Métodos e notações; representação finita de linguagens; equivalências | final |
| H | Quizzes 1–6 (verdadeiro/falso e múltipla escolha) | final |

---

## A. Panorama geral

### O que é (e o que não é) Ciência
Definição do deck: **"Ciência é uma forma sistemática de produzir conhecimento."** — parte de perguntas, hipóteses, observações, experimentos e análise de resultados.

Um resultado científico precisa ser:
- **verificável**
- **reproduzível**
- **fundamentado em evidências**
- **aberto a correções**

> "A ciência não procura apenas saber se algo funciona, mas entender **por que** funciona, **quando** funciona e quais são seus **limites**."

**O que não é ciência:** opinião pessoal sem evidências; explicação baseada apenas em "sempre fizemos assim"; resultado que ninguém verifica ou reproduz; usar termos técnicos para dar aparência científica; desenvolver um produto **não é**, automaticamente, fazer ciência; instalar programa ou configurar computador tampouco é atividade científica (embora envolva conhecimento científico).

### Ciência × Engenharia × Tecnologia
| | Pergunta-tipo / papel |
| --- | --- |
| **Ciência** | Busca compreender fenômenos e produzir conhecimento: "É possível resolver esse problema?", "Qual é o limite dessa solução?", "Esse algoritmo sempre encontra a melhor resposta?" |
| **Engenharia** | Usa conhecimento científico e técnico para construir soluções: "Como criar um sistema seguro, eficiente e confiável?", "Como fazer funcionar com custo, prazo e recursos limitados?" |
| **Tecnologia** | Conjunto de ferramentas, técnicas e artefatos para resolver problemas: linguagens de programação, frameworks, computadores, redes, bancos de dados, IA aplicada |

> "A ciência produz conhecimento, a engenharia transforma conhecimento em soluções e a tecnologia é parte do resultado e das ferramentas utilizadas."

### Contexto do Curso
**"Ciência, Engenharia e Tecnologia no Curso":** duas disciplinas focadas nos fundamentos da Ciência da Computação.

### O que é Ciência da Computação
**"É a ciência que estuda os processos computacionais."** Investiga:
- Quais problemas podem ser resolvidos por um computador?
- Quais problemas **não** podem ser resolvidos?
- Quanto tempo e memória são necessários?
- Como representar conhecimento?
- Como máquinas podem aprender?
- Como transmitir informações com segurança?

O objeto de estudo **não é só o computador físico**, mas principalmente: algoritmos, informação, modelos computacionais, linguagens, sistemas e **limites da computação**.

> Ciência da Computação **não é** "ciência dos computadores": um astrônomo não estuda apenas telescópios; um biólogo não estuda apenas microscópios; o computador é ferramenta e plataforma de execução — o foco está nos problemas, modelos, algoritmos e processos de informação.

O deck cita o filme *The Imitation Game* (2014), história de Alan Turing, com vídeos no YouTube (`watch?v=lRid96uWpqo` e `watch?v=RFe5zcX3yk0`), além de blocos sobre linguagens de programação, teoria da computação e a dificuldade (empírica) da disciplina.

## B. Motivação da disciplina

Slides com os motivos para estudar o assunto:
- **Complexidade**
- **Teoria dos autômatos**
- **Regex: expressões regulares**
- **Passo inicial para compiladores** (análise léxica etc.)
- **Computabilidade**

## C. Símbolo, cadeia e alfabeto

Série de slides "Símbolo, Cadeia e Alfabeto" + "Convenções" (3 slides) — a extração de texto reteve os títulos; definições formais exibidas em figuras. As noções centrais (retomadas na Aula 2) são:

- **Símbolo** — elemento básico de um alfabeto (pode ter mais de um caractere: ver bloco D)
- **Alfabeto ($\Sigma$)** — conjunto finito de símbolos
- **Cadeia (palavra)** — sequência finita de símbolos do alfabeto (justaposição finita)

## D. Tamanho da palavra, comprimento e cadeia vazia

- **Tamanho da Palavra (slide 19)** — número de símbolos da cadeia (conteúdo em figura)
- **Comprimento e cadeia vazia** — exemplos do texto extraído:
  - "**alfa** é nossa cadeia, que tem **comprimento 1**" (se "alfa" for símbolo único do alfabeto — ver exemplo abaixo)
  - "Observe que **'gh' é um símbolo do alfabeto** — não é 'g' e 'h', é 'gh'"
- **Cadeia vazia × conjunto vazio** — slides dedicados à distinção entre os dois (conteúdo em figura)

### Operações sobre cadeias (slides "Cadeia: ...")
- **Concatenação** — juntar duas cadeias
- **Prefixos, sufixos e subcadeias** — partes da cadeia
- **Reverso e repetição** — inverter a cadeia; repetir símbolos (potência da cadeia)

## E. Alfabeto, sentença e linguagem

**Linguagem formal:** "**Sentença é uma cadeia válida dentro de uma linguagem específica.**"

### Exemplo: Português
- Alfabeto $\Sigma = \{a, b, c, \dots, z, espaço\}$
- **Símbolo:** qualquer letra individual — c, a, ç, e
- **Cadeia:** qualquer sequência de letras — `casa` ✅ (cadeia de 4 símbolos); `xtqz` ✅ (cadeia, mas sem significado); `car ro` ✅ (cadeia com espaço)
- **Sentença** (frase válida): cadeia com sentido e correta na gramática — `o gato dorme` ✅ é sentença; `xtqz blaz` ❌ é cadeia, mas não é sentença

### Exemplo: Python
- Alfabeto $\Sigma$ = todos os caracteres válidos em código: letras, dígitos, símbolos como `+`, `=`, `"`, `(`, `)`, etc.
- **Símbolo:** `p`, `r`, `i`, `n`, `t`, `=`, `"` ...
- **Cadeia:** `print("olá")` ✅ (cadeia de símbolos válidos); `x == 5` ✅ (cadeia); `@#%` ❌ (símbolos fora do alfabeto da linguagem)
- **Sentença:** `print("olá")` ✅ (sentença válida em Python); `x == 5` ✅ (expressão booleana); `= x 5` ❌ (cadeia inválida — erro de sintaxe)

## F. Concatenação de linguagens e fecho de Kleene

### Concatenação de linguagens
"Concatenar (juntar) **duas linguagens (X e Y)**, forma uma nova Z."
- A nova linguagem $Z = XY$ contém **todas as cadeias possíveis** formadas ao juntar uma cadeia de X com uma cadeia de Y, **nesta ordem**
- O deck mostra as combinações por comprimento: combinações de comprimento 2, 3, …

### Fechamento reflexivo e transitivo — fecho de Kleene
- $*$ é o **fechamento reflexivo e transitivo** (ou **fecho de Kleene**)
- **Contém todas as cadeias possíveis com o alfabeto, inclusive a vazia**
- "… significa que é **infinito**" — ou seja, $\Sigma^*$ (todas as cadeias sobre $\Sigma$, incluindo $\epsilon$) é um conjunto infinito

## G. Métodos, notações e representação finita

- **Métodos e Notações** — convenções de escrita (conteúdo em figura)
- **Representação finita de linguagens** — como representar linguagens (possivelmente infinitas) de forma finita (motiva as gramáticas e os autômatos)
- **Equivalências** — "**G e M são duas gramáticas**": início da discussão sobre quando duas gramáticas são equivalentes (mesma linguagem gerada)

## H. Quizzes (respostas dadas no deck)

| Quiz | Pergunta | Resposta do deck |
| ---- | -------- | ---------------- |
| 1 | múltipla escolha | correta **c** |
| 2 | múltipla escolha | correta **c** |
| 3 | múltipla escolha | correta **c** |
| 4 | V ou F: definição de cadeia | **Verdadeiro** — "É a definição correta de cadeia: justaposição finita de símbolos de um alfabeto" |
| 5 | V ou F: toda cadeia pertence a uma linguagem | **Falso** — "Uma cadeia só pertence a uma linguagem se estiver explicitamente incluída nela. A linguagem é um subconjunto do conjunto de todas as possíveis cadeias" |
| 6 | V ou F: linguagem é conjunto de sentenças | **Verdadeiro** — "Linguagem é, de fato, um conjunto de sentenças – que são cadeias válidas dentro de um sistema formal" |

---

*Nota: vários slides (convenções, concatenação, prefixos/sufixos, reverso/repetição, alfabeto/sentença/linguagem) tiveram o corpo exibido em figuras; a extração de texto reteve títulos e os exemplos destacados acima. Tópicos como potência de alfabeto, conjuntos contáveis/não contáveis e diagonalização de Cantor **não aparecem no texto extraído** e foram omitidos por não constarem na fonte.*