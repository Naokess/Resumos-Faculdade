# Autômatos — 04 · Expressão Regular

> Fonte: `Aula_4_-_Expressão_Regular.txt` (decks "Expressão Regular" e trechos de "Autômatos Finitos"/Aula 3, slides 3–54; Belém, setembro de 2026) — Prof. Dr. Diego Abreu
> Escopo: equivalência entre formalismos (gramáticas regulares ↔ autômatos finitos ↔ expressões regulares), conversões nos dois sentidos, gramática regular, conjunto regular, expressão regular, leis algébricas e exercícios — apenas o que consta no texto extraído

---

## Visão geral do deck

| Bloco | Assunto | Slides |
| ----- | ------- | ------ |
| A | Roteiro da Aula 4 | 3 |
| B | Equivalência entre formalismos | 4–5, 14 |
| C | Gramáticas Regulares → Autômatos Finitos | 6–9 |
| D | Autômatos Finitos → Gramática Linear à Direita | 10–13 |
| E | Expressões Regulares → Autômatos Finitos | 15–20 |
| F | Autômatos Finitos → Expressões Regulares | 21–26 |
| G | Gramática Regular: definição | 27–28 |
| H | Gramática Regular: conjunto regular | 29–32 |
| I | Expressão Regular e leis algébricas | 33–37 |
| J | Exercícios: Expressão Regular | 38–54 |

---

## A. Roteiro da Aula (slide 3)

- Revisão da Aula 3
- Autômatos Finitos
- Gramáticas Regulares
- Conjuntos e Expressões Regulares

## B. Equivalência entre formalismos (slides 4–5 e 14)

O tema central do deck: **gramáticas regulares, autômatos finitos e expressões regulares são formalismos equivalentes** — todos descrevem exatamente as **linguagens regulares** (conteúdo em figura). As conversões entre eles são percorridas nos dois sentidos:

| Origem → Destino | Slides |
| ---------------- | ------ |
| Gramáticas Regulares → Autômatos Finitos | 6–9 |
| Autômatos Finitos → Gramática Linear à Direita | 10–13 |
| Expressões Regulares → Autômatos Finitos | 15–19 |
| **Expressões Regulares → Autômatos Finitos: Exemplo 2** | 20 |
| Autômatos Finitos → Expressões Regulares | 21–26 |

## C. Gramáticas Regulares → Autômatos Finitos (slides 6–9)

Construção de um AF a partir de uma gramática regular — **cada não-terminal vira estado; cada produção $A \to aB$ vira transição $A \xrightarrow{a} B$** (slides 6–9; detalhes em figura).

## D. Autômatos Finitos → Gramática Linear à Direita (slides 10–13)

Conversão inversa: de um autômato finito para uma gramática **linear à direita** (produções da forma $A \to aB$ ou $A \to \epsilon$) — slides 10–13 (conteúdo em figura).

## E. Expressões Regulares → Autômatos Finitos (slides 15–20)

- Construção de AF a partir de expressão regular, com composição de sub-autômatos (15–19)
- **Exemplo 2 (20):** exemplo resolvido da conversão (conteúdo em figura)

## F. Autômatos Finitos → Expressões Regulares (slides 21–26)

Conversão inversa: derivar a expressão regular que descreve a linguagem aceita por um AF (slides 21–26; conteúdo em figura).

## G. Gramática Regular — definição (slides 27–28)

Definição de gramática regular e sua relação com as linguagens regulares (conteúdo em figura).

## H. Conjunto Regular (slides 29–32)

- **Gramática Regular: Conjunto Regular (29–30):** o que é um conjunto regular
- **Exemplo de Conjunto Regular (30)** ✅
- **Exemplo 2 de Conjunto Regular (31)** ✅
- **Exemplo 3 de Conjunto Regular (32)** ✅

*(Exemplos numerados 1, 2 e 3, conforme títulos extraídos; conteúdo em figura.)*

## I. Expressão Regular (slides 33–37)

- **Expressão Regular (33–35):** definição de expressão regular e seus **operadores** (conteúdo em figura)
- **Exemplos (35):** exemplos de expressões regulares
- **Expressão e Conjuntos Regulares (36):** relação entre a notação de expressão e os conjuntos regulares
- **Leis algébricas das expressões regulares (37):** propriedades algébricas (ex.: comutatividade/associatividade de certas operações, identidades com $\epsilon$ e $\emptyset$) — conteúdo em figura

## J. Exercícios: Expressão Regular (slides 38–54)

17 slides de exercícios sobre expressões regulares (38–54) — enunciados em figura; bloco de prática do deck.

---

*Nota: a definição formal de expressão regular e a listagem dos operadores (união, concatenação, estrela de Kleene etc.) estão exibidas em figuras nos slides 33–36 e não aparecem no texto extraído — não foram reproduzidas por não constarem na fonte.*