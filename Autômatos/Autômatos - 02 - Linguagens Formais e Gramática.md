# Autômatos — 02 · Linguagens Formais e Gramática

> Fonte: `Aula_2_-_Linguagens_Formais_e_Gramática.txt` (slides 57–106 do deck "Conceitos Básicos de Linguagens (Unidade I)", após a revisão da Aula 1) — Prof. Dr. Diego Abreu
> Escopo: gramáticas (definição e exemplos), forma sentencial, derivação direta, derivação e derivação não-trivial, sentença, linguagem definida por gramática, gramáticas equivalentes, notações, exercícios, reconhecedores e Hierarquia de Chomsky — apenas o que consta no texto extraído
> Ponte: os slides 2–56 do mesmo arquivo-fonte (símbolo, alfabeto, cadeia, convenções, concatenação, fecho de Kleene, linguagem/sentença, quizzes — rotulados "Aula 1") estão resumidos na nota "Autômatos — 01 · Introdução e Conceitos Fundamentais"

---

## Visão geral do deck

| Bloco | Assunto | Slides |
| ----- | ------- | ------ |
| A | Roteiro da Aula 2 | 57 |
| B | Gramáticas: definição e exemplo | 58–63 |
| C | Forma sentencial, derivação direta, derivação, sentença | 64–69 |
| D | Linguagem definida por uma gramática; equivalência; notações | 70–75 |
| E | Exercícios de construção de gramáticas | 76–84 |
| F | Linguagens, Gramáticas e Conjuntos | 85–86 |
| G | Reconhecedores: componentes e configuração | 88–98 |
| H | Autômatos e Hierarquia de Chomsky | 99–106 |

---

## A. Roteiro da Aula (slide 57)

- ✓ Conceitos Gerais
- Gramáticas
- Linguagens, Gramáticas e Conjuntos
- Reconhecedores
- Hierarquia de Chomsky
- Exercícios

## B. Gramáticas — definição e exemplo (slides 58–63)

- **Gramáticas (58–59):** definição formal de gramática (conteúdo apresentado em figura no slide; a extração de texto reteve o título)
- **Gramáticas: Exemplo (60–62):** exemplo de gramática passo a passo em três slides (conteúdo em figura)
- **Gramáticas (63):** continuação — detalhes em figura

*Obs.: a definição formal rigorosa de gramática (quádrupla com alfabetos de terminais/não-terminais, produções e símbolo inicial) é exibida em figura nos slides 58–59 e não aparece no texto extraído — conforme a regra, não é reproduzida aqui.*

## C. Forma sentencial e derivações (slides 64–69)

### Forma Sentencial
- É **qualquer cadeia intermediária** que aparece durante a geração de uma sentença
- S (símbolo inicial) é **sempre** uma forma sentencial
- Se você tem uma cadeia como $\alpha \rho \beta$ e aplica uma regra $\rho \to \gamma$, o resultado $\alpha\gamma\beta$ **também é forma sentencial**

### Derivação Direta (slide 64)
- É a aplicação de **uma única regra** da gramática
- Notação: $\alpha \rho \beta \Rightarrow_G \alpha \gamma \beta$
- Significado: aplicamos uma produção $\rho \to \gamma$ dentro da cadeia
- Observações importantes:
  - **→** representa a **produção** (regra na gramática)
  - **⇒** representa a **derivação** (aplicação da regra na cadeia)

### Derivação (slide 67)
- É uma **sequência de derivações diretas** (zero ou mais)
- Notação: $\alpha \Rightarrow^* \mu$ (zero ou mais etapas de derivação)
- Exemplo do slide: $$S \Rightarrow A \Rightarrow 12 \Rightarrow^* w$$

### Derivação Não-Trivial
- É uma derivação que usa **pelo menos uma regra de produção**
- Notação: $\alpha \Rightarrow^+ \mu$

### Sentença (slide 67)
- Se você consegue derivar $w$ a partir de $S$ e $w$ contém **somente terminais**, então $w$ é uma **sentença**
- $w$ também é uma **forma sentencial**
- Notação: $$S \Rightarrow^+ w, \quad w \in \Sigma^*$$

## D. Linguagem definida por uma gramática (slides 70–75)

- **Linguagem definida por uma gramática (70–73):** quatro slides sobre como a gramática $G$ define sua linguagem $L(G)$ (conteúdo em figura)
- **Gramáticas equivalentes (74):** o que torna duas gramáticas equivalentes — retoma a ideia "G e M são duas gramáticas" vista na Aula 1 (conteúdo em figura)
- **Notações (75):** convenções de notação para gramáticas (conteúdo em figura)

## E. Exercícios — exemplos de gramáticas (slides 76–84)

Exercícios que pedem a gramática para linguagens específicas (alfabeto $\{a, b\}$ implícito nos enunciados):

| Slide | Linguagem pedida |
| ----- | ---------------- |
| 76 | Exercício (apresentação) |
| 77–79 | Cadeias que **começam com aa** |
| 80–81 | Cadeias que **não começam com aa** |
| 82 | Cadeias que **terminam com bbb** |
| 83 | Cadeias que **contêm a subcadeia aabbb** |
| 84 | Cadeias que **possuem comprimento $\geq 3$** |

## F. Linguagens, Gramáticas e Conjuntos (slides 85–86)

Relação entre os três conceitos: linguagem como conjunto de sentenças, gramática como gerador (conteúdo em figura, título extraído).

## G. Reconhecedores (slides 88–98)

Slide 87 (roteiro): Revisão · Gramáticas · Linguagens, Gramáticas e Conjuntos · Reconhecedores · Hierarquia de Chomsky · Exercícios.

| Slide | Tema |
| ----- | ---- |
| 88 | **Reconhecedores:** características dos componentes |
| 89 | Reconhecedores (conceito) |
| 90 | Forma geral de um reconhecedor |
| 91 | Fita de Entrada |
| 92 | Cursor |
| 93 | Máquina de Estados |
| 94 | Memória Auxiliar |
| 95 | Características dos componentes (continuação) |
| 96 | Configuração |
| 97 | Configuração inicial e final |
| 98 | Movimentação |

*(Conteúdo detalhado exibido em figuras; a extração reteve os títulos.)*

## H. Autômatos e Hierarquia de Chomsky (slides 99–106)

- **Autômatos (99–100):** autômatos como reconhecedores de linguagens (conteúdo em figura)
- **Hieraquia de Chomsky (102–105) e Hierarquia de Chomsky (106):** a classificação das gramáticas/linguagens — grafia "Hieraquia" nos slides 102–105 e "Hierarquia" no 106, como no original (conteúdo em figura; os tipos de gramática da hierarquia não constam no texto extraído)

---

*Nota: os tópicos "árvore de derivação" e "ambiguidade", listados no roteiro de estudo, **não constam no texto extraído** dos slides desta aula — foram omitidos conforme a regra de fidelidade à fonte.*