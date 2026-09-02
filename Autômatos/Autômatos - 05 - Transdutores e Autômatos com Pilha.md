# Autômatos — 05 · Transdutores e Autômatos com Pilha

> Fonte: `Aula_5_-_Transdutores_e_Automatos_Com_Pilha.txt` (deck "Transdutores e Autômatos com Pilha", slides 3–49; Belém, outubro de 2026) — Prof. Dr. Diego Abreu
> Escopo: transdutores finitos (Máquina de Moore e de Mealy), teorema dos transdutores, práticas/exercícios (máquina de doces, máquina de sorvete) e autômato com pilha — apenas o que consta no texto extraído

---

## Visão geral do deck

| Bloco | Assunto | Slides |
| ----- | ------- | ------ |
| A | Roteiro da Aula 5 | 3 |
| B | Transdutores Finitos (autômatos com saída) | 4–5 |
| C | Máquina de Moore e de Mealy | 6–9 |
| D | Teorema para os Transdutores | 10 |
| E | Exercícios 1 e 2 (Mealy) — máquina de doces | 11–14 |
| F | Exercício 3 (Moore) | 15–16 |
| G | Para casa — máquina de sorvete | 17 |
| H | Autômato com Pilha | 18–44 |
| I | Exemplos de questão para prova | 45–49 |

---

## A. Roteiro da Aula (slide 3)

- Revisão Transdutores Finitos (Autômatos com Saída)
  - Máquina de Moore
  - Máquina de Mealy
- Práticas de Transdutores
- Autómatos com Pilha *(grafia do original no slide)*

## B. Transdutores Finitos (slides 4–5)

**Transdutores Finitos = autômatos com saída**: além de reconhecer, produzem uma **saída** a cada passo (conteúdo em figura). Dois modelos:
- **Máquina de Moore** — a saída depende **apenas do estado**
- **Máquina de Mealy** — a saída depende da **transição** (estado + símbolo lido)

## C. Máquina de Moore e de Mealy (slides 6–9)

| Slide | Tema |
| ----- | ---- |
| 6 | Máquina de Moore (definição/estrutura) |
| 7 | Máquina de Moore: **Exemplo** |
| 8 | Máquina de Mealy (definição/estrutura) |
| 9 | Máquina de Mealy: **Exemplo** |

*(Detalhes em figura.)*

## D. Teorema para os Transdutores (slide 10)

Teorema sobre a relação de equivalência entre os modelos de Moore e Mealy (conteúdo em figura).

## E. Prática — Exercícios 1 e 2 (slides 11–14)

**Exercício 1 (11):** exercício de Mealy (enunciado em figura).

**Exercício 2 (12–14) — máquina de doces (Mealy):**
> "Uma máquina de doces que custa **R$ 2,00**. Podemos usar moedas de **R$ 0,50 (a)**, **R$ 1,00 (b)** e **R$ 2,00 (c)**."

Situação acompanhada: o transdutor deve acumular o valor inserido e liberar o doce ao atingir R$ 2,00. Combinações que totalizam exatamente R$ 2,00:

| Combinação | Soma |
| ---------- | ---- |
| c | R$ 2,00 ✅ (conferido: 2,00) |
| b + b | R$ 2,00 ✅ (conferido: 1,00 + 1,00 = 2,00) |
| b + a + a | R$ 2,00 ✅ (conferido: 1,00 + 0,50 + 0,50 = 2,00) |
| a + a + a + a | R$ 2,00 ✅ (conferido: 4 × 0,50 = 2,00) |

*(Montagem da máquina Mealy com estados = valor acumulado; conteúdo em figura.)*

## F. Prática — Exercício 3 (slides 15–16)

Destaque textual do slide: "**Em Moore, a saída depende apenas do estado**" — reformulação do mesmo exercício no modelo de Moore (saída atrelada aos estados, não às transições).

## G. Para casa (slide 17)

> **"Para Casa em Grupo de até 6 Pessoas — Adapte os transdutores para o cenário: Máquina de Sorvete.** custa **R$ 4,00**. Aceita: **R$ 1,00 (a)**, **R$ 2,00 (b)** e **R$ 5,00 (c)**. Há um **reset/retirar (r)** para retornar ao início após a entrega."

Combinações que totalizam exatamente R$ 4,00:

| Combinação | Soma |
| ---------- | ---- |
| b + b | R$ 4,00 ✅ (conferido: 2,00 + 2,00 = 4,00) |
| b + a + a | R$ 4,00 ✅ (conferido: 2,00 + 1,00 + 1,00 = 4,00) |
| a + a + a + a | R$ 4,00 ✅ (conferido: 4 × 1,00 = 4,00) |

*(A moeda c = R$ 5,00 ultrapassa o valor e demanda troco/reset; a entrada r retorna ao estado inicial após a entrega.)*

## H. Autômato com Pilha (slides 18–44)

- **Autômato com Pilha (18–19):** introdução — autômato finito com **memória auxiliar do tipo pilha** (LIFO), capaz de reconhecer linguagens livres de contexto (conteúdo em figura)
- **Pilha (20) e Pilhas (21):** funcionamento da pilha — inserção/remoção apenas no topo (conteúdo em figura)
- **Autômato com Pilha (22–44):** 23 slides com definição formal, componentes (estados, alfabeto de entrada, alfabeto da pilha, transições com operações de empilhar/desempilhar) e exemplos (conteúdo em figura; a extração reteve os títulos)

## I. Exemplos de questão para prova (slides 45–49)

Cinco slides de "**Exemplo de Questão para Prova**" sobre transdutores/autômatos com pilha (conteúdo em figura).

---

*Nota sobre escopo: o roteiro de estudo associa AFND e conversão AFND→AFD a esta aula; esse conteúdo pertence ao deck da **Aula 3** (notas em "Autômatos — 03 · Autômatos Finitos"), não ao texto desta aula — percorra lá as notas de equivalência AFDN ↔ AFD e AFND com transição em vazio.*